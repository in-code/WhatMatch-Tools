// ==UserScript==
// @name         AFT - Copier les disponibilités
// @namespace    AFT-Tools
// @version      1.3.8
// @description  Copier et appliquer des profils horaires sans sauvegarde AFT automatique
// @match        https://tennis.tppwb.be/*
// @grant        GM_setClipboard
// @grant        GM_getValue
// @grant        GM_setValue
// @grant        unsafeWindow
// @downloadURL  https://raw.githubusercontent.com/in-code/WhatMatch-Tools/main/tools/aft-disponibilites/whatmatch-tools.user.js
// @run-at       document-idle
// ==/UserScript==
(function () {
    'use strict';
    const KEY = 'aft-profiles-v1';
    const days = ['Lun','Mar','Mer','Jeu','Ven','Sam','Dim'];
    const empty = name => ({name, hours: Array(7).fill('')});
    let profiles = GM_getValue(KEY, [empty('Profil A'), empty('Profil B')]);
    let selected = 0, busy = false;
    const rows = () => [...document.querySelectorAll('#playerAvailabilities > .row')];
    const slots = row => [...row.querySelectorAll('.row[data-guid]')];
    const checkbox = row => row.querySelector('input[type="checkbox"][data-date]');
    const inputs = slot => ['timeFrom','timeTo'].map(n => slot.querySelector(`input[name="${n}"]`));
    const format = v => v.trim().replace(/:00$/, 'h').replace(':','h');
    function label(row) {
        const m = row.querySelector('.col-sm-3')?.textContent.trim().match(/^(\S+)\.\s*(\d{2})\//);
        if (!m) throw Error('Date non reconnue');
        return [m[1][0].toUpperCase()+m[1].slice(1), m[2]];
    }
    function extract() {
        return rows().map(row => {
            const l = label(row).join(' '), c = checkbox(row);
            if (!c) throw Error('Case indisponibilité introuvable : '+l);
            if (c.checked) return l+' ❌';
            const times = slots(row).map(s => {
                const [a,b] = inputs(s);
                if (!a?.value || !b?.value) throw Error('Horaire incomplet : '+l);
                return format(a.value)+'–'+format(b.value);
            });
            if (!times.length) throw Error('Aucun créneau : '+l);
            return l+' '+times.join(' / ');
        }).join('\n');
    }
    function parseTime(t) {
        const m = t.trim().match(/^(\d{1,2})(?:h(?:(\d{2}))?|:(\d{2}))?$/i);
        if (!m) throw Error('Heure invalide : '+t);
        const h=Number(m[1]), min=Number(m[2]||m[3]||0);
        if(h>23 || min>59) throw Error('Heure invalide : '+t);
        return String(h).padStart(2,'0')+':'+String(min).padStart(2,'0');
    }
    function parseDay(text) {
        text=text.trim();
        if (/^(❌|x)$/i.test(text)) return [];
        if (!text) return null;
        const result=text.split('/').map(part => {
            const pair=part.split(/[-–—]/);
            if(pair.length!==2) throw Error('Créneau invalide : '+part);
            const a=parseTime(pair[0]), b=parseTime(pair[1]);
            if(a>b) throw Error('Début après fin : '+part);
            return [a,b];
        }).sort((a,b)=>a[0].localeCompare(b[0]));
        for(let i=1;i<result.length;i++) if(result[i][0]<=result[i-1][1]) throw Error('Créneaux qui se chevauchent');
        return result;
    }
    const wait = ms => new Promise(resolve=>setTimeout(resolve,ms));
    async function until(fn, message, timeout=1500) {
        const deadline=Date.now()+timeout;
        while(Date.now()<deadline){ if(fn()) return; await wait(50); }
        throw Error(message);
    }
    function widget(input) {
        const jq=unsafeWindow.jQuery;
        return input && jq && jq(input).data('kendoTimePicker');
    }
    function setTime(input,time) {
        const w=widget(input);
        if(!w) throw Error('Composant Kendo TimePicker inaccessible');
        // Utiliser le format horaire natif, sans imposer une date arbitraire.
        const slot = input.closest('.row[data-guid]');
        const pair = slot ? inputs(slot) : [input];
        const snapshot = () => pair.map(i => {
            const k = widget(i), v = k?.value();
            return { champ: i?.name, affichage: i?.value,
                valeur: v && typeof v.toISOString === 'function' ? v.toISOString() : v };
        });
        const before = snapshot();
        w.value(time);
        const afterValue = snapshot();
        if(input.value !== time) {
            console.warn('[AFT-Tools] Heure refusée par Kendo avant change', { cible: input.name, heure: time, before, afterValue });
            throw Error('Heure refusée avant change : '+time+' (affichée : '+(input.value||'vide')+')');
        }
        w.trigger('change');
        const afterChange = snapshot();
        if(input.value !== time || pair.some((i, j) => i !== input && i.value !== before[j].affichage)) {
            console.warn('[AFT-Tools] Correction horaire après change', { cible: input.name, heure: time, before, afterValue, afterChange });
            throw Error('Le formulaire a corrigé une borne après change : '+time+' (affichée : '+(input.value||'vide')+')');
        }
    }
    // V1.2.7 : attendre les deux widgets, puis préparer les deux bornes avant change.
    function matchesTime(input, time) {
        const v=widget(input)?.value();
        return !!v && typeof v.getTime==='function' && Number.isFinite(v.getTime()) &&
            v.getHours()*60+v.getMinutes()===Number(time.slice(0,2))*60+Number(time.slice(3)) && input.value===time;
    }
    async function readyPair(row, index) {
        const deadline=Date.now()+12000;
        let previous=null;
        while(Date.now()<deadline){
            const slot=slots(row)[index];
            const pair=slot?inputs(slot):[null,null];
            const ws=pair.map(widget);
            if(pair.every(i=>i && i.isConnected) && ws.every(w=>w && typeof w.value==='function' && typeof w.trigger==='function')){
                if(previous && pair.every((i,j)=>i===previous.pair[j] && ws[j]===previous.ws[j])) return pair;
                previous={pair,ws};
            } else previous=null;
            await wait(100);
        }
        throw Error('Initialisation des deux horaires non confirmée (créneau '+(index+1)+')');
    }
    function setPair(pair, target) {
        const [a,b]=pair, ws=pair.map(widget);
        const order=target[0]>b.value?[1,0]:[0,1];
        // Aucun événement change tant que les deux valeurs internes ne sont pas valides.
        for(const j of order) ws[j].value(target[j]);
        if(!pair.every((input,j)=>matchesTime(input,target[j])))
            throw Error('Kendo a refusé une borne avant validation : '+target.join('–'));
        for(const j of order){
            ws[j].trigger('change');
            if(!pair.every((input,k)=>matchesTime(input,target[k])))
                throw Error('Le formulaire a corrigé une borne : '+target.join('–'));
        }
    }
    function verifyDay(row,c,target) {
        if(!row.isConnected || c.checked!==!target.length) throw Error('État de la journée différent du profil');
        if(!target.length) return;
        const ss=slots(row);
        if(ss.length!==target.length || ss.some((slot,i)=>!inputs(slot).every((input,j)=>matchesTime(input,target[i][j]))))
            throw Error('Créneaux affichés ou valeurs Kendo différents du profil');
    }
    // La suppression n'est pas présente dans le HTML fourni : seuls les boutons explicites sont acceptés.
    function removeButton(slot) {
        return [...slot.querySelectorAll('button[type="button"]')].find(b =>
            /removeAvailability|deleteAvailability/i.test(b.className) ||
            /supprimer.*(créneau|disponibilit)|remove availability/i.test(b.title||'') ||
            b.querySelector('.glyphicon-minus, .glyphicon-trash, .glyphicon-remove'));
    }
    const defaultCache = new Map();
    const fallback = () => ({week:[['09:00','23:30']], weekend:[['09:00','23:30']], source:'Horaires de secours (09h–23h30)'});
    function tournamentId() {
        const form=document.querySelector('#playerAvailabilities');
        const context=form && directContexts.get(form);
        if(context) return context.idTournoi;
        const ids=[...new Set([...document.querySelectorAll('a[data-url*="/MyAFT/Tooltip/TournamentDetails/"]')].map(a=>a.dataset.url.match(/\/(\d+)\/?$/)?.[1]).filter(Boolean))];
        return ids.length===1 ? ids[0] : null;
    }
    function readDefaults(doc) {
        const heading=[...doc.querySelectorAll('#tabTournamentDetailInfo h5')].find(h=>h.textContent.trim()==='Disponibilités demandées');
        if(!heading || heading.nextElementSibling?.tagName!=='UL') throw Error('Section horaires introuvable');
        const categories=new Map();
        for(const li of heading.nextElementSibling.querySelectorAll('li')){
            const name=li.querySelector('strong')?.textContent.trim().replace(/:$/,'').trim();
            if(!['Jeunes','Adultes'].includes(name)) continue;
            const text=li.textContent.replace(/\s+/g,' ').trim();
            const m=text.match(/de\s*(\d{1,2}:\d{2})?\s*à\s*(\d{1,2}:\d{2})?\s*en semaine\s*[-–—]\s*de\s*(\d{1,2}:\d{2})?\s*à\s*(\d{1,2}:\d{2})?\s*le week-end/i);
            if(!m) throw Error('Format des horaires inconnu');
            const pair=(a,b)=>{if(!a||!b)return [];return parseDay(a+'-'+b);};
            categories.set(name,{week:pair(m[1],m[2]),weekend:pair(m[3],m[4])});
        }
        if(categories.size!==2) throw Error('Catégories incomplètes');
        const populated=[...categories.values()].filter(v=>v.week.length||v.weekend.length);
        if(!populated.length) return {week:[],weekend:[],source:'Horaires officiels non renseignés'};
        if(populated.length===1 || JSON.stringify(populated[0])===JSON.stringify(populated[1])) return {...populated[0],source:'Horaires officiels du tournoi'};
        return {...fallback(),source:'Horaires jeunes/adultes différents : horaires de secours (09h–23h30)'};
    }
    async function tournamentDefaults() {
        const id=tournamentId(); if(!id)return fallback();
        if(defaultCache.has(id))return defaultCache.get(id);
        const controller=new AbortController(), timer=setTimeout(()=>controller.abort(),10000);
        try{
            const response=await fetch('/MyAFT/Competitions/TournamentDetail/'+id,{credentials:'same-origin',signal:controller.signal});
            if(!response.ok)throw Error('HTTP '+response.status);
            const result=readDefaults(new DOMParser().parseFromString(await response.text(),'text/html'));
            defaultCache.set(id,result);return result;
        }catch(e){console.warn('[AFT-Tools] Horaires du tournoi indisponibles',e);return fallback();}finally{clearTimeout(timer);}
    }
    let lastDefaultSource='';
    async function apply(profile) {
        if (readOnlyAvailability()) throw Error('Disponibilités en lecture seule');
        const plan=profile.hours.map((v,i)=>{try{return parseDay(v);}catch(e){throw Error(days[i]+' : '+e.message);}});
        const defaults=plan.some(v=>v===null)?await tournamentDefaults():null;
        lastDefaultSource=defaults?.source||'';
        if (readOnlyAvailability()) throw Error('Disponibilités en lecture seule');
        const rs=rows();
        if(!rs.length) throw Error('Formulaire introuvable');
        // Précontrôle : aucun changement si un composant indispensable manque déjà.
        const jobs=rs.map(row=>{
            const [day,num]=label(row), index=days.indexOf(day);
            const c=checkbox(row); if(index<0||!c) throw Error('Journée non reconnue');
            const target=plan[index]??(index>=5?defaults.weekend:defaults.week), ss=slots(row);
            if(target.length && !c.checked){
                if(!ss.length || ss.some(s=>inputs(s).some(i=>!widget(i)))) throw Error(day+' '+num+' : composants horaires indisponibles');
                if(target.length>ss.length && !row.querySelector('button.addAvailability')) throw Error(day+' '+num+' : ajout de créneau introuvable');
                if(target.length<ss.length && ss.filter(s=>removeButton(s)).length<ss.length-target.length) throw Error(day+' '+num+' : supprimer manuellement les créneaux excédentaires avant application');
            }
            return {row,c,target,day,num};
        });
        if(!confirm('Appliquer le profil « '+profile.name+' » à toutes les dates ? Les horaires saisis seront remplacés dans le formulaire, sans sauvegarde AFT.'+(lastDefaultSource?'\n'+lastDefaultSource:''))) return false;
        for(const {row,c,target,day,num} of jobs){
            try {
                const reactivated=c.checked && target.length>0;
                if(c.checked!==!target.length) c.click();
                if(c.checked!==!target.length) throw Error('Case non modifiée');
                if(!target.length) continue;
                if(reactivated){
                    await until(()=>slots(row).length>0 && inputs(slots(row)[0]).every(i=>i && i.getClientRects().length && widget(i)), 'Réactivation non confirmée',12000);
                    await readyPair(row,0);
                }
                const desiredCount=reactivated && target.length>1 ? 1 : target.length;
                while(slots(row).length>desiredCount){
                    const ss=slots(row), b=[...ss].reverse().map(removeButton).find(Boolean);
                    if(!b) throw Error('Suppression non reconnue');
                    b.click(); await until(()=>slots(row).length<ss.length,'Suppression non confirmée',12000);
                }
                // Renseigner les créneaux existants avant d'ajouter les suivants :
                // l'AFT peut calculer les limites du nouveau créneau à partir du précédent.
                for(let i=0;i<target.length;i++){
                    if(i>=slots(row).length){
                        const n=slots(row).length, b=row.querySelector('button.addAvailability');
                        if(!b) throw Error('Ajout non reconnu');
                        b.click();
                        await until(()=>slots(row).length>n,'Ajout non confirmé',12000);
                    }
                    const pair=await readyPair(row,i);
                    setPair(pair,target[i]);
                }
                // Après réactivation, les ajouts AFT peuvent modifier le premier créneau.
                // Réappliquer uniquement les bornes divergentes, avec un nombre borné de passes.
                if(reactivated && target.length>1){
                    for(let pass=0;pass<2;pass++){
                        await wait(150);
                        for(let i=0;i<target.length;i++){
                            const pair=await readyPair(row,i);
                            if(!pair.every((input,j)=>matchesTime(input,target[i][j])))setPair(pair,target[i]);
                        }
                    }
                }
                verifyDay(row,c,target);
            } catch(e){throw Error(day+' '+num+' : '+e.message+' — application éventuellement partielle. Vérifier la grille avant toute sauvegarde.');}
        }
        // Contrôle global après les événements déclenchés pour toutes les journées.
        for(const {row,c,target,day,num} of jobs){
            try{verifyDay(row,c,target);}catch(e){throw Error(day+' '+num+' : '+e.message+' — application éventuellement partielle. Vérifier la grille avant toute sauvegarde.');}
        }
        return true;
    }
    // V1.2 — identité graphique C2 ; styles isolés du formulaire officiel.
    const css = `
    #aft-profile-tools, .aft-profile-dialog { --vm-ink:#34252B; --vm-accent:#6F4855; --vm-bg:#F8F0EC; --vm-border:#E1CFD2; color:var(--vm-ink); font-family:inherit; }
    #aft-profile-tools { display:block; width:100%; max-width:none; box-sizing:border-box; align-self:stretch; clear:both; background:var(--vm-bg); border:1px solid var(--vm-border); border-radius:10px; padding:14px; margin:10px 0 14px; }
    #aft-profile-tools .vm-heading { display:flex; flex-wrap:wrap; align-items:baseline; gap:6px 16px; margin-bottom:12px; }
    #aft-profile-tools .vm-heading strong { font-size:17px; font-weight:600; }
    #aft-profile-tools .vm-heading small, #aft-profile-tools .vm-credit { font-size:11px; color:var(--vm-accent); }
    #aft-profile-tools .vm-credit { margin:8px 0 0; }
    #aft-profile-tools .vm-credit a { color:inherit; text-decoration:underline; }
    #aft-profile-tools .vm-actions { display:flex; flex-wrap:wrap; align-items:center; gap:7px; }
    #aft-profile-tools .vm-btn, .aft-profile-dialog .vm-btn { display:inline-flex; align-items:center; justify-content:center; gap:6px; border:1px solid var(--vm-border); border-radius:7px; padding:8px 10px; background:white; color:var(--vm-ink); font:inherit; font-size:13px; line-height:1.35; cursor:pointer; }
    #aft-profile-tools .vm-primary, .aft-profile-dialog .vm-primary { background:var(--vm-accent); border-color:var(--vm-accent); color:white; }
    #aft-profile-tools .vm-btn:hover:not(:disabled), .aft-profile-dialog .vm-btn:hover:not(:disabled) { box-shadow:inset 0 0 0 1px var(--vm-accent); }
    #aft-profile-tools .vm-btn:disabled { opacity:.5; cursor:default; }
    #aft-profile-tools select, .aft-profile-dialog input, .aft-profile-dialog select { border:1px solid var(--vm-border); color:var(--vm-ink); border-radius:7px; }
    #aft-profile-tools .vm-status { display:flex; align-items:center; gap:7px; color:var(--vm-accent); background:#F0E3E4; border-radius:5px; padding:7px 9px; margin-top:10px; font-size:13px; width:fit-content; max-width:100%; }
    #aft-profile-tools .vm-status[hidden], #aft-profile-tools details[hidden] { display:none !important; }
    #aft-profile-tools .vm-status[data-error="true"] { color:#842B35; background:#F9DFDF; }
    #aft-profile-tools svg, .aft-profile-dialog svg { flex:none; vertical-align:middle; }
    #aft-profile-tools details { margin-top:10px; padding:9px 12px; background:white; border:1px solid var(--vm-border); border-radius:7px; }
    #aft-profile-tools summary { cursor:pointer; color:var(--vm-accent); }
    .aft-profile-dialog { padding:20px; max-width:95vw; width:510px; border:1px solid var(--vm-border); border-radius:10px; background:var(--vm-bg); }
    .aft-profile-dialog::backdrop { background:rgba(52,37,43,.35); }
    .aft-profile-dialog h3 { margin-top:0; color:var(--vm-ink); }
    /* Compact layout: keep each native picker and its neighbouring controls together. */
    #playerAvailabilities > .row > .col-sm-3 { width:22%; }
    #playerAvailabilities > .row > .col-sm-4 { width:31%; }
    #playerAvailabilities > .row > .col-sm-5 { width:47%; }
    #playerAvailabilities .vm-step-line { display:flex; flex-wrap:wrap; align-items:center; gap:3px; }
    #playerAvailabilities .vm-step-line > .k-timepicker { width:82px !important; min-width:0; flex:0 0 82px; margin:0 !important; }
    #playerAvailabilities .vm-step { flex:0 0 17px; width:17px; min-width:17px; height:26px; padding:0; margin:0; border:0; border-radius:3px; background:transparent; color:#6F4855; display:inline-flex; justify-content:center; align-items:center; font-size:15px; font-weight:600; line-height:1; cursor:pointer; }
    #playerAvailabilities .vm-step-line > button:not(.vm-step) { flex-shrink:0; margin:0; }
    @media (max-width:767px) { #playerAvailabilities > .row > .col-sm-3, #playerAvailabilities > .row > .col-sm-4, #playerAvailabilities > .row > .col-sm-5 { width:auto; } }
    #playerAvailabilities .vm-step:hover:not(:disabled) { background:#E1CFD2; }
    #playerAvailabilities .vm-step:disabled { opacity:.45; cursor:default; }
    #aft-profile-tools button:focus-visible, .aft-profile-dialog button:focus-visible, #playerAvailabilities .vm-step:focus-visible { outline:2px solid #6F4855; outline-offset:2px; }

    .aft-availability-actions { display:flex; flex-direction:column; align-items:flex-start; gap:0.25em; }
    .btn.aft-direct-availability {
        display:inline-flex; align-items:center; gap:0.35em; max-width:100%;
        padding:0; border:0; background:none; font:inherit; text-align:left; white-space:normal;
    }
    .btn.aft-direct-availability:focus-visible { outline:auto; }
    /* The availability form modal uses a compact layout. */
    @media (max-width:449px) {
        .modal.aft-availability-modal { padding:0 !important; }
        .aft-availability-modal .modal-dialog { width:100% !important; margin:0 !important; }
        .aft-availability-modal .modal-body { padding:0 !important; }
    }
    @media (max-width:356px) {
        .aft-availability-modal #collapse_availabilities > .panel-body {
            --aft-padding:clamp(3px, calc(50vw - 163.5px), 15px);
            padding-left:var(--aft-padding) !important;
            padding-right:var(--aft-padding) !important;
        }
        #playerAvailabilities .vm-step-line .k-timepicker {
            --aft-time-width:clamp(73px, calc(50vw - 81.5px - var(--aft-padding, 3px)), 82px);
            width:var(--aft-time-width) !important;
            flex:0 0 var(--aft-time-width) !important;
        }
    }
    `;
    const style=document.createElement('style');style.id='aft-vm-style';style.textContent=css;document.head.append(style);
    const iconPaths={
        settings:'<circle cx="12" cy="12" r="3"/><path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.09a2 2 0 0 1 1 1.73v.5a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.38a2 2 0 0 0-.73-2.73l-.15-.09a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.73l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"/>',
        copy:'<rect width="14" height="14" x="8" y="8" rx="2"/><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"/>',
        help:'<circle cx="12" cy="12" r="10"/><path d="M9.09 9a3 3 0 0 1 5.83 1c0 2-3 3-3 3M12 17h.01"/>',
        info:'<circle cx="12" cy="12" r="10"/><path d="M12 16v-4M12 8h.01"/>',
        availability:'<path d="M3 9h17M7 3v4m9-4v4M10 19H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2h13a2 2 0 0 1 2 2v3"/><circle cx="17" cy="17" r="5"/><path d="M17 14.5V17l1.5 1"/>',
        chart:'<path d="M3 4v16h18M7 17v-6h3v6zM12 17V8h3v9zM17 17V5h3v12z"/>'
    };
    function icon(name){const el=document.createElement('span');el.setAttribute('aria-hidden','true');el.style.display='inline-flex';el.innerHTML='<svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">'+iconPaths[name]+'</svg>';return el;}
    function notify(message,error=false){const status=document.querySelector('#aft-profile-tools .vm-status');if(!status)return;status.hidden=!message;status.dataset.error=String(error);status.querySelector('.vm-status-text').textContent=message;}
    const minutes = value => {const t=parseTime(value);return Number(t.slice(0,2))*60+Number(t.slice(3));};
    const asTime = n => String(Math.floor(n/60)).padStart(2,'0')+':'+String(n%60).padStart(2,'0');
    function proposed(input,delta){
        const slot=input.closest('.row[data-guid]'), row=input.closest('#playerAvailabilities > .row');
        if(!slot||!row||checkbox(row)?.checked||busy)return null;
        const [a,b]=inputs(slot), w=widget(input);if(!a||!b||!w)return null;
        const n=minutes(input.value)+delta;
        // Respecter les limites du widget et empêcher l'inversion du créneau.
        const min=w.min(),max=w.max();
        const bound=d=>d.getHours()*60+d.getMinutes();
        if(n<0||n>1439||(min && typeof min.getHours==='function' && n<bound(min))||(max && typeof max.getHours==='function' && n>bound(max)))return null;
        const from=input===a?n:minutes(a.value),to=input===b?n:minutes(b.value);
        // Les commandes rapides gardent au moins 30 minutes entre les bornes.
        if(to-from<30)return null;
        for(const other of slots(row)){if(other===slot)continue;const [x,y]=inputs(other);if(x?.value&&y?.value&&from<=minutes(y.value)&&to>=minutes(x.value))return null;}
        return asTime(n);
    }
    function readOnlyAvailability(form = document.querySelector('#playerAvailabilities')) {
        if (!form) return false;
        if (directContexts.get(form)?.canEdit === false) return true;
        const scope = form.closest('.modal') || form;
        if (/vous ne pouvez plus modifier vos disponibilités/i.test(scope.textContent)) return true;
        const dayControls = [...form.querySelectorAll('input[type="checkbox"][data-date]')];
        return dayControls.length > 0 && dayControls.every(control => control.matches(':disabled'));
    }

    function refreshSteps(){document.querySelectorAll('#playerAvailabilities .vm-step').forEach(b=>{const input=document.getElementById(b.dataset.input);try{b.disabled=!input||proposed(input,Number(b.dataset.delta))===null;}catch(e){b.disabled=true;}});}
    function mountSteps(){
        if (readOnlyAvailability()) {
            document.querySelectorAll('#playerAvailabilities .vm-step').forEach(button => button.remove());
            return;
        }
        document.querySelectorAll('#playerAvailabilities .vm-step').forEach(b=>{if(!document.getElementById(b.dataset.input))b.remove();});
        for(const slot of document.querySelectorAll('#playerAvailabilities .row[data-guid]')){
            const host=slot.querySelector('.col-sm-12');
            if(!host) continue;
            const pair=inputs(slot);
            if(pair.some(i=>!i || !i.id || !i.closest('.k-timepicker'))) continue;
            host.classList.add('vm-step-line');
            for(const input of pair){
                const wrapper=input.closest('.k-timepicker');
                for(const delta of [-30,30]){
                    if([...host.querySelectorAll('.vm-step')].some(b=>b.dataset.input===input.id&&Number(b.dataset.delta)===delta))continue;
                    const b=document.createElement('button');b.type='button';b.className='vm-step';b.dataset.delta=delta;b.dataset.input=input.id;b.textContent=delta<0?'−':'+';
                    b.title=(delta<0?'Retirer':'Ajouter')+' 30 minutes à l’heure '+(input.name==='timeFrom'?'de début':'de fin');b.setAttribute('aria-label',b.title);
                    b.addEventListener('click',()=>{try{const current=document.getElementById(b.dataset.input);if(!current||readOnlyAvailability())return;const next=proposed(current,delta);if(next===null)return;setTime(current,next);notify('Horaire modifié — non sauvegardé sur l’AFT.');}catch(e){notify(e.message+' — vérifier la grille.',true);}finally{refreshSteps();}});
                    if(delta<0)wrapper.before(b);else wrapper.after(b);
                }
            }
        }
        refreshSteps();
    }
    function button(text, fn) {
        const b=document.createElement('button'); b.type='button'; b.className='vm-btn'; b.textContent=text; b.addEventListener('click',fn); return b;
    }
    function configure(refresh) {
        const dialog=document.createElement('dialog');
        dialog.className='aft-profile-dialog';
        const draft=JSON.parse(JSON.stringify(profiles)); let idx=selected;
        function render(){
            dialog.replaceChildren();
            const title=document.createElement('h3');title.textContent='Profils horaires';dialog.append(title);
            const select=document.createElement('select');select.className='form-control';
            draft.forEach((p,i)=>{const o=new Option(p.name,i);select.add(o);}); select.value=idx;
            select.onchange=()=>{idx=Number(select.value);render();};dialog.append(select);
            const name=document.createElement('input');name.className='form-control';name.value=draft[idx].name;name.style.margin='8px 0';name.oninput=()=>{draft[idx].name=name.value;select.options[idx].text=name.value;};dialog.append(name);
            const note=document.createElement('p');note.textContent='Heures de début acceptées : 17h–20h / 09h–11h30. ❌ = indisponible. Champ vide = horaires du tournoi (ou horaires de secours).';dialog.append(note);
            days.forEach((day,i)=>{const line=document.createElement('label');line.style.cssText='display:flex;align-items:center;gap:12px;margin:6px 0;';const text=document.createElement('span');text.textContent=day;text.style.width='45px';const input=document.createElement('input');input.className='form-control';input.value=draft[idx].hours[i];input.placeholder='Par défaut';input.oninput=()=>draft[idx].hours[i]=input.value;line.append(text,input);dialog.append(line);});
            const controls=document.createElement('div');controls.style.cssText='display:flex;flex-wrap:wrap;gap:6px;margin-top:12px';
            controls.append(button('+ Ajouter',()=>{let n=1;while(draft.some(p=>p.name.toLowerCase()==='profil '+n))n++;draft.push(empty('Profil '+n));idx=draft.length-1;render();}));
            controls.append(button('Supprimer',()=>{if(draft.length>1&&confirm('Supprimer ce profil local ?')){draft.splice(idx,1);idx=Math.max(0,idx-1);render();}}));
            controls.append(button('Enregistrer les profils',()=>{try{const names=new Set();for(const p of draft){p.name=p.name.trim();if(!p.name||names.has(p.name.toLowerCase()))throw Error('Noms vides ou en double');names.add(p.name.toLowerCase());p.hours.forEach(v=>{if(v.trim())parseDay(v);});}GM_setValue(KEY,draft);profiles=draft;selected=idx;dialog.close();refresh();}catch(e){alert(e.message);}}));
            controls.append(button('Annuler',()=>dialog.close()));dialog.append(controls);
        }
        dialog.addEventListener('close',()=>dialog.remove());document.body.append(dialog);render();dialog.showModal();
    }
    function mount(){
        const container=document.querySelector('#playerAvailabilities');
        const previous=document.getElementById('aft-profile-tools');
        if(!container) { previous?.remove(); return; }
        const readOnly=readOnlyAvailability(container);
        if(previous?.nextElementSibling===container && previous.dataset.readOnly===String(readOnly)) return;
        previous?.remove();
        const bar=document.createElement('div');bar.id='aft-profile-tools';bar.className='vm-panel';
        bar.dataset.readOnly=String(readOnly);
        const select=document.createElement('select');select.className='form-control';select.style.width='auto';
        function refresh(){select.replaceChildren();profiles.forEach((p,i)=>select.add(new Option(p.name,i)));select.value=selected;}
        select.onchange=()=>selected=Number(select.value);refresh();
        const status=document.createElement('div');status.className='vm-status';status.setAttribute('role','status');status.hidden=true;const statusText=document.createElement('span');statusText.className='vm-status-text';status.append(icon('info'),statusText);
        const applyBtn=button('Appliquer le profil',async()=>{if(busy)return;busy=true;applyBtn.disabled=true;configBtn.disabled=true;select.disabled=true;notify('');refreshSteps();try{if(await apply(profiles[selected]))notify('Profil appliqué — non sauvegardé sur l’AFT.'+(lastDefaultSource?' '+lastDefaultSource+'.':''));}catch(e){notify(e.message,true);alert(e.message);}finally{busy=false;applyBtn.disabled=false;configBtn.disabled=false;select.disabled=false;refreshSteps();}});
        const configBtn=button('Configurer',()=>configure(refresh));
        const copy=button('Copier la grille',()=>{if(busy)return;try{const text=extract();if(!text)throw Error('Aucune donnée');GM_setClipboard(text,'text');notify('Disponibilités copiées.');}catch(e){alert(e.message);}});
        select.title='Choisir le profil hebdomadaire à appliquer.';
        applyBtn.title='Remplit la grille affichée après confirmation, sans la sauvegarder sur l’AFT.';
        configBtn.title='Créer, modifier ou supprimer les profils enregistrés localement.';
        copy.title='Copier les horaires actuellement affichés, même non sauvegardés.';
        const help=document.createElement('details');
        help.hidden=true;
        const summary=document.createElement('summary');
        summary.textContent='ⓘ Aide — profils et disponibilités';
        summary.style.cursor='pointer';
        help.append(summary);
        const instructions=document.createElement('ol');
        instructions.style.cssText='margin:8px 0;padding-left:22px';
        for(const text of [
            'Configurer les profils : renseigner les jours souhaités, puis enregistrer localement. Ajouter permet de créer autant de profils que nécessaire.',
            'Saisie : 17h–20h ; 09h–11h30 ; 09h–10h / 17h–20h pour deux créneaux ; ❌ pour une journée indisponible.',
            'Champ vide : horaires officiels du tournoi, selon semaine ou week-end. Si aucun horaire officiel n’est renseigné : indisponible. Si la récupération échoue ou les catégories diffèrent : secours 09h–23h30.',
            'Les plages indiquent les heures de début de match acceptées, pas la durée de présence.',
            'Choisir un profil puis cliquer sur Appliquer le profil : les horaires de toutes les dates sont remplacés après confirmation.',
            'Les boutons − et + autour des heures modifient les heures de 30 minutes. Le + vert de l’AFT ajoute toujours un créneau.',
            'Vérifier et ajuster la grille si nécessaire. Copier la grille permet de la coller dans un agenda.',
            'Seul le bouton Sauver de l’AFT enregistre officiellement les horaires. Le script ne le déclenche jamais.'
        ]) {const li=document.createElement('li');li.textContent=text;instructions.append(li);}
        help.append(instructions);
        const heading=document.createElement('div');heading.className='vm-heading';const title=document.createElement('strong');title.textContent='Assistant disponibilités';const subtitle=document.createElement('small');subtitle.textContent=readOnly?'Lecture seule':'Extension locale · non officielle';heading.append(title,subtitle);
        const credit = document.createElement('p');
        credit.className = 'vm-credit';
        const origin = document.createElement('a');
        origin.href = 'https://whatmatch.be/';
        origin.target = '_blank';
        origin.rel = 'noopener noreferrer';
        origin.textContent = 'WhatMatch.be';
        credit.append('Un outil gratuit proposé par ', origin);

        const actions=document.createElement('div');actions.className='vm-actions';const lab=document.createElement('span');lab.textContent='Profil';select.setAttribute('aria-label','Profil horaire');applyBtn.classList.add('vm-primary');configBtn.prepend(icon('settings'));copy.prepend(icon('copy'));
        const helpBtn=button('Aide',()=>{help.hidden=!help.hidden;help.open=!help.hidden;helpBtn.setAttribute('aria-expanded',String(!help.hidden));});helpBtn.prepend(icon('help'));helpBtn.setAttribute('aria-expanded','false');
        if(readOnly) actions.append(copy);
        else actions.append(lab,select,applyBtn,configBtn,copy,helpBtn);
        bar.append(heading,actions,status,help,credit);container.before(bar);
    }
    // V1.3.0 — navigation, separate from the profile engine.
    const directContexts = new WeakMap();
    let directPending = null, navBusy = false;
    function syncAvailabilityModal() {
        const form = document.querySelector('#playerAvailabilities');
        const modal = form?.closest('.modal');
        for (const other of document.querySelectorAll('.modal.aft-availability-modal')) {
            if (other !== modal) other.classList.remove('aft-availability-modal');
        }
        if (modal) modal.classList.add('aft-availability-modal');
        if (directPending && form && form !== directPending.previous) {
            directContexts.set(form, directPending.data);
            directPending.finish();
        }
    }
    function registrationParams(menu) {
        const url = new URL(menu.dataset.url, location.origin);
        if (url.origin !== location.origin || url.pathname !== '/MyAFT/ContextMenu/TournamentsContextMenu') throw Error('Menu AFT inattendu');
        return url;
    }
    const availabilityPath = '/MyAFT/TournamentSubscription/PlayerUnavailabilities';
    const availabilitySelector = `a[data-url*="${availabilityPath}"]`;
    const registrationKeys = [
        ['idTournoi', 'IdTournoi'],
        ['idCategory', 'IdCategory'],
        ['idUnavailability', 'IDUnavailability']
    ];
    const tournamentPath = id => '/MyAFT/Competitions/TournamentDetail/' + id;

    function registrationContext(params) {
        const context = {};
        for (const [key, param] of registrationKeys) {
            const value = params.get(param);
            if (!/^\d+$/.test(value ?? '')) throw Error('Inscription AFT non reconnue');
            context[key] = value;
        }
        return context;
    }

    function availabilityParams(link) {
        const url = new URL(link.dataset.url, location.origin);
        if (url.origin !== location.origin || url.pathname !== availabilityPath) throw Error('Lien AFT inattendu');
        return url.searchParams;
    }

    function matchesRegistration(params, context) {
        return registrationKeys.every(([key]) => params.get(key) === context[key]);
    }

    function nativeConsultationLink(root, context, canEdit) {
        const links = [...root.querySelectorAll(availabilitySelector)].filter(link => {
            if (!/^showMyPopover\(this\);?$/.test(link.getAttribute('onclick')?.trim() ?? '')) return false;
            try {
                const params = availabilityParams(link);
                return matchesRegistration(params, context) &&
                    params.get('isPopover')?.toLowerCase() === 'true' &&
                    (canEdit || params.get('canEdit')?.toLowerCase() !== 'true');
            } catch {
                return false;
            }
        });
        if (links.length > 1) throw Error('Plusieurs liens de consultation pour cette inscription');
        return links[0];
    }

    async function readAftHtml(url, signal, headers) {
        const response = await fetch(url, {credentials: 'same-origin', signal, headers});
        if (!response.ok) throw Error('HTTP '+response.status);
        if (response.redirected) throw Error('Page AFT redirigée. Vérifier la connexion et réessayer.');
        return new DOMParser().parseFromString(await response.text(), 'text/html');
    }

    async function findConsultation(menuDoc, context, canEdit, signal) {
        const fromMenu = nativeConsultationLink(menuDoc, context, canEdit);
        if (fromMenu) return fromMenu;

        const detail = await readAftHtml(tournamentPath(context.idTournoi), signal);
        const tab = detail.querySelector('a[data-target="#tabTournamentDetailCategory"][data-url]');
        if (!tab) throw Error('Onglet Catégories introuvable sur la fiche du tournoi');
        const categories = new URL(tab.dataset.url, location.origin);
        if (categories.origin !== location.origin ||
            categories.pathname !== '/MyAFT/Competitions/TournamentDetailCategories' ||
            categories.searchParams.get('idTournoi') !== context.idTournoi) throw Error('Onglet Catégories inattendu');
        const categoryDoc = await readAftHtml(categories.href, signal, {'X-Requested-With': 'XMLHttpRequest'});
        const link = nativeConsultationLink(categoryDoc, context, canEdit);
        if (!link) throw Error('Lien « Voir mes disponibilités » introuvable pour cette inscription');
        return link;
    }

    async function openDirect(menu, button, graphical = false) {
        if (navBusy || busy) return;
        navBusy = true; button.disabled = true;
        let timer, controller;
        const finish = () => {
            clearTimeout(timer);
            directPending = null; navBusy = false; button.disabled = false;
        };
        try {
            const url = registrationParams(menu);
            const context = registrationContext(url.searchParams);
            controller = new AbortController();
            timer = setTimeout(()=>controller.abort(),10000);
            const doc = await readAftHtml(url.href, controller.signal);
            const checkRegistration = () => {
                if (!menu.isConnected || !button.isConnected || registrationParams(menu).href !== url.href) {
                    throw Error('Inscription actualisée : réessayer');
                }
            };
            checkRegistration();
            const availability = doc.querySelector(availabilitySelector);
            const params = availability ? availabilityParams(availability) : null;
            if (params && !matchesRegistration(params, context)) throw Error('Inscription AFT incohérente');
            const canEdit = params?.get('canEdit')?.toLowerCase() === 'true';
            if (graphical || (!canEdit && params?.get('canEdit')?.toLowerCase() !== 'false')) {
                const link = await findConsultation(doc, context, canEdit, controller.signal);
                checkRegistration();
                if (graphical) {
                    if (typeof unsafeWindow.showMyPopover !== 'function') {
                        throw Error('Fenêtre de consultation indisponible. Utiliser le lien de la catégorie sur la fiche du tournoi.');
                    }
                    button.dataset.url = link.dataset.url;
                    finish();
                    unsafeWindow.showMyPopover(button);
                    return;
                }
            }
            clearTimeout(timer);
            const data = {...context, canEdit};
            if (typeof unsafeWindow.showSubscriptionModal !== 'function') throw Error('Fonction AFT indisponible');
            const link = document.createElement('a');
            link.dataset.url = '/MyAFT/TournamentSubscription/PlayerAvailabilities';
            link.dataset.description = 'Disponibilités';
            link.dataset.subscription = 'true';
            directPending = {data,previous:document.querySelector('#playerAvailabilities'),finish};
            timer = setTimeout(()=>{finish();alert('Assistant AFT : formulaire non détecté. Vérifier la connexion et réessayer.');},15000);
            // Create the payload in the page realm for Firefox/Violentmonkey.
            unsafeWindow.showSubscriptionModal(link,unsafeWindow.JSON.parse(JSON.stringify(data)));
        } catch (error) {
            finish(); alert('Assistant AFT : '+error.message);
        }
    }
    function mountRegistrationButtons() {
        for (const menu of document.querySelectorAll('#divMyRegistrationsData .hamburger[data-url]')) {
            const card = menu.closest('dl.grid-data-item');
            if (!card || card.querySelector('.aft-availability-actions')) continue;
            try {
                registrationContext(registrationParams(menu).searchParams);
                const button = document.createElement('button');
                button.type = 'button';
                button.className = 'btn btn-link aft-direct-availability';
                button.append(icon('availability'), 'Disponibilités');
                button.title = 'Ouvrir la grille textuelle des disponibilités';
                button.addEventListener('click',()=>openDirect(menu,button));

                const graph = document.createElement('button');
                graph.type = 'button';
                graph.className = button.className;
                graph.append(icon('chart'), 'Présentation graphique');
                graph.addEventListener('click',()=>openDirect(menu,graph,true));

                const row = document.createElement('dd');
                row.className = 'aft-availability-actions';
                row.append(button, graph);
                const category = card.querySelector(
                    ':scope > dd a[href*="/MyAFT/Competitions/TournamentDetail/"], ' +
                    ':scope > dd a[data-url*="/MyAFT/Competitions/TournamentDetail/"]'
                )?.closest('dd');
                if (category) category.after(row);
                else card.append(row);
            } catch (error) { console.warn('[AFT-Tools] Inscription non reconnue',error); }
        }
    }
    function update(){syncAvailabilityModal();mount();mountSteps();mountRegistrationButtons();}
    update();new MutationObserver(update).observe(document.body,{childList:true,subtree:true});
    document.addEventListener('click',e=>{if(directPending && e.target.closest?.('a.hamburger, [data-dismiss="modal"], a[onclick*="showMyPopover"], a[onclick*="showPlayerAvailabilities"]'))directPending.finish();},true);
    document.addEventListener('change',e=>{if(e.target.closest?.('#playerAvailabilities'))refreshSteps();});
    document.addEventListener('click',e=>{if(e.target.closest?.('#playerAvailabilities'))setTimeout(refreshSteps,0);});
})();
