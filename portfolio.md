---
name: Path Recorder per Owlbear Rodeo
tagline: Registra un percorso, e il personaggio lo ripete
description: Estensione per Owlbear Rodeo che salva il percorso di un personaggio con posizione, rotazione e tempo, e lo riproduce uguale su tutti i computer del tavolo. Animazione locale e sincronizzazione via broadcast.
highlight: SDK 3.x · animazione sincronizzata · Vite
stack:
  linguaggi: [JavaScript]
  frontend: [Vite]
  backend: [API]
types: [tool, game, automation]
priority: 5
status: finished
start_date: 2024-11
end_date: 2024-12
---

Un'estensione per Owlbear Rodeo che registra il percorso di un personaggio e lo fa ripetere uguale a tutto il tavolo.

## Contesto

In Owlbear Rodeo, la piattaforma che usavo per giocare di ruolo online, far muovere un personaggio lungo un percorso ripetibile significa spostarlo a mano pezzo per pezzo, e ogni giocatore vede il movimento solo se qualcuno lo rifà. Volevo registrare un tragitto una volta e poterlo far ripetere al personaggio, uguale per tutto il tavolo.

## Il mio ruolo

Progetto personale, interamente mio: l'estensione, l'interfaccia, la registrazione dei punti e la sincronizzazione tra i client.

## Screenshot

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/TechAle/owlbear-path-recorder/main/docs/screenshots/panel.jpg" alt="Pannello con un percorso registrato" width="300"></td>
  </tr>
</table>

## Cosa fa

- **Registra un percorso**: dal menu contestuale del personaggio (il token sulla mappa) si avvia la registrazione, si muove il personaggio e i punti finiscono salvati sul token, ognuno con posizione, rotazione e tempo.
- **Gestisce i percorsi**: un pannello elenca i percorsi del personaggio, e da lì si rinominano, si cancellano, si tolgono singoli punti o si sposta un punto nella posizione attuale.
- **Riproduce il percorso**: il token segue il tragitto con la stessa tempistica della registrazione, e tutti i client vedono lo stesso movimento.

## Architettura

Estensione JavaScript con l'SDK di Owlbear Rodeo (versione 3.x), costruita con Vite. I percorsi stanno nei metadati dell'oggetto (`Path-Recorder/path`), quindi viaggiano con il token e sopravvivono al ricaricamento della scena.

L'animazione è applicata localmente su ogni client con `OBR.scene.local.updateItems`, mentre i messaggi `OBR.broadcast` (`startAnimating`, `stopAnimating`, `joined`, `reasume`) tengono allineato il tavolo quando qualcuno entra dopo o la scena viene ricaricata. Il manifest dell'estensione è in `public/manifest.json`.

## Scelte tecniche

- **Percorso dentro il token**: nessun database e nessun salvataggio separato da tenere sincronizzato. Il percorso è un dato dell'oggetto, e chi ha il token ha il percorso.
- **Animazione locale, eventi condivisi**: ognuno muove il token sul proprio client, e il broadcast dice solo quando partire e quando fermarsi. È più leggero che inviare ogni posizione a tutti.
- **Ripresa per chi arriva dopo**: i segnali `joined` e `reasume` servono a rimettere in pari un client che si è collegato a metà animazione.
- **Menu contestuale dell'SDK**: la registrazione parte dal menu del token invece che da un pannello separato, così resta dove l'utente sta già guardando.

## Stato e limiti

Il progetto è concluso: funziona con l'SDK 3.x di Owlbear Rodeo ed è quello che usavo nei miei giochi.

I limiti: i percorsi non hanno un'interfaccia di modifica grafica, quindi si correggono punto per punto dal pannello; e l'animazione è pensata per token di personaggio, non per oggetti qualsiasi della scena.
