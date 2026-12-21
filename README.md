# ha-blueprints

Collezione di blueprint per automazioni Home Assistant, organizzate per categoria.

## Contenuto del repository

```
.
├── .gitignore
├── LICENSE
├── README.md
└── blueprints
    ├── controllers
    │   ├── ikea-e2489-matter.yaml
    │   └── ikea-e2490-matter.yaml
    ├── generic
    │   ├── ikea-klippbok-leak-detector.yaml
    │   └── shelly-2.5PM-switch-virtual-buttons.yaml
    └── hooks
        ├── hook-uhb-cover.yaml
        ├── hook-uhb-light.yaml
        └── hook-uhb-media_player.yaml
```

## Blueprint disponibili

### Controllers

- `blueprints/controllers/ikea-e2489-matter.yaml`  
  🎮 Controller - IKEA BILRESA E2489 Dual Button (Matter · Unified)  
  Gestisce click singolo/doppio e long press/release, con emissione evento `uhb_controller_event`.

- `blueprints/controllers/ikea-e2490-matter.yaml`  
  🎮 Controller - IKEA BILRESA E2490 Scroll Wheel (Matter · Unified)  
  Gestisce canali 1/2/3, click singolo/doppio, long press/release e rotazione rotella, con emissione evento `uhb_controller_event`.

### Hooks

- `blueprints/hooks/hook-uhb-cover.yaml`  
  🪝 Hook - UHB Controller Cover (Matter · Unified)  
  Usa gli eventi `uhb_controller_event` per controllare una cover.

- `blueprints/hooks/hook-uhb-light.yaml`  
  🪝 Hook - UHB Controller Light (Matter · Unified)  
  Usa gli eventi `uhb_controller_event` per controllare una luce con logica avanzata per E2489/E2490.

- `blueprints/hooks/hook-uhb-media_player.yaml`  
  🪝 Hook - UHB Controller Media Player (Matter · Unified)  
  Usa gli eventi `uhb_controller_event` per controllare un media player (play/pause e volume).

### Generic

- `blueprints/generic/ikea-klippbok-leak-detector.yaml`  
  💧 Allerta perdite per sensori selezionati (Matter)  
  Monitora sensori leakage, invia notifiche su bagnato e rientro.
  Include finestra rientro configurabile (1-30 minuti), notifiche mobile opzionali,
  messaggi personalizzabili e azioni personalizzate su bagnato/asciutto.

- `blueprints/generic/shelly-2.5PM-switch-virtual-buttons.yaml`  
  🖲️ Shelly 2.5PM - Emulazione gesti su due pulsanti  
  Associa azioni a pressione singola, lunga, doppia e tripla su due entità evento.
  Riconosce doppie e triple pressioni entro una finestra temporale configurabile.

## Importare un blueprint in Home Assistant

In Home Assistant:

1. Apri **Impostazioni > Automazioni e scene > Blueprint**.
2. Seleziona **Importa blueprint**.
3. Incolla l'URL diretto `raw.githubusercontent.com` del blueprint.
4. Seleziona **Anteprima blueprint**, verifica nome e input, quindi conferma con
   **Importa blueprint**.

Per creare un'automazione dal blueprint importato, apri nuovamente la pagina
**Blueprint**, seleziona il blueprint dall'elenco e premi **Crea automazione**.
La modifica degli input e delle entità deve essere fatta nella nuova automazione,
non nel file originale del blueprint.

È possibile usare anche i link automatici riportati sotto: essi aprono la pagina
**Importa blueprint** in Home Assistant tramite My Home Assistant. Il pulsante
funziona solo se My Home Assistant è configurato per puntare alla propria istanza.

| Blueprint | Link diretto | Importa |
|---|---|---|
| Controller IKEA BILRESA E2489 | <a href="https://raw.githubusercontent.com/napalmz/ha-blueprints/main/blueprints/controllers/ikea-e2489-matter.yaml" target="_blank" rel="noopener noreferrer">File YAML</a> | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fnapalmz%2Fha-blueprints%2Fmain%2Fblueprints%2Fcontrollers%2Bikea-e2489-matter.yaml" target="_blank" rel="noopener noreferrer"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Importa blueprint in Home Assistant"></a> |
| Controller IKEA BILRESA E2490 | <a href="https://raw.githubusercontent.com/napalmz/ha-blueprints/main/blueprints/controllers/ikea-e2490-matter.yaml" target="_blank" rel="noopener noreferrer">File YAML</a> | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fnapalmz%2Fha-blueprints%2Fmain%2Fblueprints%2Fcontrollers%2Bikea-e2490-matter.yaml" target="_blank" rel="noopener noreferrer"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Importa blueprint in Home Assistant"></a> |
| Hook UHB Cover | <a href="https://raw.githubusercontent.com/napalmz/ha-blueprints/main/blueprints/hooks/hook-uhb-cover.yaml" target="_blank" rel="noopener noreferrer">File YAML</a> | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fnapalmz%2Fha-blueprints%2Fmain%2Fblueprints%2Fhooks%2Fhook-uhb-cover.yaml" target="_blank" rel="noopener noreferrer"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Importa blueprint in Home Assistant"></a> |
| Hook UHB Light | <a href="https://raw.githubusercontent.com/napalmz/ha-blueprints/main/blueprints/hooks/hook-uhb-light.yaml" target="_blank" rel="noopener noreferrer">File YAML</a> | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fnapalmz%2Fha-blueprints%2Fmain%2Fblueprints%2Fhooks%2Fhook-uhb-light.yaml" target="_blank" rel="noopener noreferrer"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Importa blueprint in Home Assistant"></a> |
| Hook UHB Media Player | <a href="https://raw.githubusercontent.com/napalmz/ha-blueprints/main/blueprints/hooks/hook-uhb-media_player.yaml" target="_blank" rel="noopener noreferrer">File YAML</a> | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fnapalmz%2Fha-blueprints%2Fmain%2Fblueprints%2Fhooks%2Fhook-uhb-media_player.yaml" target="_blank" rel="noopener noreferrer"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Importa blueprint in Home Assistant"></a> |
| Allerta perdite IKEA KLIPPBOK | <a href="https://raw.githubusercontent.com/napalmz/ha-blueprints/main/blueprints/generic/ikea-klippbok-leak-detector.yaml" target="_blank" rel="noopener noreferrer">File YAML</a> | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fnapalmz%2Fha-blueprints%2Fmain%2Fblueprints%2Fgeneric%2Bikea-klippbok-leak-detector.yaml" target="_blank" rel="noopener noreferrer"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Importa blueprint in Home Assistant"></a> |
| Shelly 2.5PM pulsanti virtuali | <a href="https://raw.githubusercontent.com/napalmz/ha-blueprints/main/blueprints/generic/shelly-2.5PM-switch-virtual-buttons.yaml" target="_blank" rel="noopener noreferrer">File YAML</a> | <a href="https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fnapalmz%2Fha-blueprints%2Fmain%2Fblueprints%2Fgeneric%2Fshelly-2.5PM-switch-virtual-buttons.yaml" target="_blank" rel="noopener noreferrer"><img src="https://my.home-assistant.io/badges/blueprint_import.svg" alt="Importa blueprint in Home Assistant"></a> |

## Note rapide

- Le blueprint nella cartella `controllers` emettono eventi custom `uhb_controller_event`.
- Le blueprint nella cartella `hooks` consumano gli eventi `uhb_controller_event` per pilotare entità specifiche.
- Le blueprint nella cartella `generic` sono automazioni standalone.
