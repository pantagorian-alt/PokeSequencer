# Wat is Nieuw

## V2.16 Beta

- D-pad omhoog verhoogt nu en omlaag verlaagt waardes van rotaries (grote stappen).
- Compressor opnieuw gebouwd: duwt drums er duidelijk bovenuit en maakt alles
  zwaarder met automatische makeup-gain; elke preset (drums, pads, lead, keys,
  arp, bass) heeft een eigen EQ. Drumsamples met FX uit in de drummixer worden
  nu altijd gecomprimeerd.
- Schonere reverb en shimmer op alle effectkanalen (geen gekraak meer).
- PokeFM Attack/Decay/Sustain/Release draaien nu met de klok mee (0-100%) zoals
  Brightness; Sustain kraakt niet meer.
- PokeFM start nu met Piano 1 uit `rom1a.syx`; INIT Voice is verwijderd. Als die
  bank ontbreekt, wordt de eerste beschikbare voice gebruikt. Zonder SysEx-voices
  blijft PokeFM stil en verschijnt een melding dat patches ontbreken.
- Pianoroll: noten langer dan 16 steps kunnen over meerdere pagina's worden
  getrokken (pagina schuift mee) en klinken als één noot.
- De pianorol-preview start direct bij het indrukken van de knop. Velocity
  bepaalt nu ook het volume van PokeSynth-bass, naast FM-, granular- en MIDI-noten.
- Pianoroll: houd B ingedrukt + D-pad omhoog/omlaag voor velocity in stappen van
  5%; het percentage staat onderin en wordt meegekopieerd bij kopiëren/plakken.
- Pianoroll onthoudt de laatste nootlengte en velocity tot je de pianoroll sluit.
- Crashes worden in één bestand gelogd: `error logs/crash-log.txt` (apparaat,
  OS, tijdstip en reden).
- Granular: nieuwe flowmodus Fixed Pitch (random flow die jouw pitch, positie
  en smartbeat behoudt).
- In Fixed Pitch blijven Wow/Flutter en Tracking handmatig instelbaar; granular
  shimmer heeft nu een sterkere, een octaaf verschoven galmstaart.
- Granular: ritmepresets vervangen door een random-knop (X) voor het gekozen
  aantal slices (4, 8, 16, 32, 64).
- Granular en drumkits: druk op B op de sample-/kitregel voor een lijst. Houd X
  ingedrukt in de samplelijst voor een preview. B + links/rechts werkt nog.
- Basic Synth Kit staat altijd in de drumkitlijst, ook als dit de huidige
  startkit is. De granular-reverb- en shimmer-return zijn verhoogd zodat ze bij
  de zachtere grain-uitvoer goed hoorbaar blijven.
- Drumpresets: Dust Circuit en Glass Pulse zijn nu Analog Boom en Digital
  Punch; Studio Dry en Crystal Lab (helder, experimenteel) toegevoegd.

## V2.15 Beta

- Fullscreen KNULLI-uitvoer en SDL-schaling op basis van de logische resolutie
  toegevoegd voor de Anbernic RG40XXV en TrimUI Brick.
- Buildtarget `make trimui` toegevoegd; gebruikt dezelfde ARM64-KNULLI-build
  als Anbernic en controleert de GLIBC-compatibiliteitsgrens.
- Mono/stereo-opname via een door ALSA aangeboden ingebouwde microfoon
  toegevoegd, zonder monitoring; USB-aansluitmeldingen blijven werken.
- CR-78- en Lo-Fi-drumsamplekits toegevoegd.
- Snel bladeren door SysEx-klanken in het PokeFM-menu toegevoegd met B+
  links/rechts.
- Alle 13 fabrieks-SysEx-banken opgenomen in het pakket; een ontbrekende
  bankbibliotheek wordt nu zichtbaar in de patchbrowser.
- De meegeleverde demo wordt hersteld als projectslot 1 ontbreekt, zonder een
  bestaand project te vervangen.
- Terugvalweergave voor de rotary-knop toegevoegd en de vierkante beat-arcering
  op sequencerstappen in alle thema's door afgeronde arcering vervangen.

## V2.10

- De bijgewerkte PANTA-DEMOLOOP V2 meegeleverd, inclusief reservekopie.
- De meegeleverde granular-samples vervangen door de vier actuele Anbernic-samples.

## V2.08

- Options toegevoegd met MIDI/USB, thema, about en blijvende A/B-spiegeling.
- Drumswing en accentstappen toegevoegd, evenals PokeSynth Noise.
- Pitch-envelope van PokeFM vervangen door acht klankvormende macro's.
- Random Smart vervangen door Random + Smartbeat met beatgerichte graingrootte.
- Random + Smartbeat varieert vooral korte en middelgrote maatvaste grains,
  inclusief gepuncteerde ritmes, met af en toe een lange grain; vier ritmepresets
  schakelen mee met het aantal slices en gebruiken maximaal 64 stappen.
- Drumaccenten duidelijker hoorbaar gemaakt; gewone stappen blijven normaal.
- Graingrootte met stappen van 50/150 ms en veiligere samplekeuze toegevoegd.
- PANTA DEMO-LOOP V2 meegeleverd zonder bestaande projectsaves te overschrijven.

- Sidechainsterkte en een British-compressormodus voor drums toegevoegd.
- Compressorgevoeligheid en optisch geïnspireerde respons verbeterd, Bass-preset,
  krachtigere drumcompressie en subtiele LA-2A-geïnspireerde verzadiging toegevoegd.
- Paginakopie en handmatige paginakeuze in de pianorol toegevoegd; een volledig
  patroon plakken neemt nu ook de patroonlengte over.
- Performance-knoppen en voortgangslampjes gecorrigeerd.
- Maximaal zes tracks zichtbaar in de lijst; drum-FX blijft in de mixer.
- Per ongeluk een drumkit wisselen door alleen B te drukken voorkomen.

## V2.06

- Audioreactieve Mirror EQ toegevoegd en de zeven screensavers opnieuw geordend.
- Oscilloscoop vernieuwd met een randloos, oud en gebogen CRT-beeld.
- Cassette en bandrecorder starten en stoppen geleidelijk.

## V2.04

- Het tekstlogo in de headers iets dichter bij de paginatitel geplaatst.
- Duidelijke vierstapsgroepen terug in de pianorol en meer contrast in OP-Who?.
- Eerste fabriekspatch heet Basic Bass Patch; oude slot-1- en legacy-saves
  blijven met X en Y bereikbaar in de PokeSynth-laadlijst.
- Na laden van kits, patches en SysEx-stemmen opent direct de editor.
- Beatgesynchroniseerde granular-flow Random Smart toegevoegd.
- Dubbele sidechainregelaars uit parameterpagina's verwijderd.
- Performance-pads vernieuwd, met staplampjes en X/Y voor mute/solo.
- Patroonlengtes 4, 8 en 48 toegevoegd, tekstlogo in headers vernieuwd en
  play/pauze en rotary's in Hellfire en OP-Who? gecorrigeerd.

- Leesbaarder lettertype, duidelijke rotary-selectie en vierstapsgroepen.
- Twee nieuwe thema's: Hellfire en OP-Who?.
- Drie FX-pagina's met flanger, compressie en afzonderlijke shimmer.
- PokeFM opent met Piano 1 en bladert per SysEx-bestand.
- Nieuwe PokeSynth-fabriekspatches en Basic Synth Kit.
- Audioreactieve oscilloscoop en vernieuwd spectrumlandschap.
- Performance-indicatoren verplaatst en dubbele BPM verwijderd.

## V2.02

- De verouderde Wavetable-track en samplemap verwijderd; nieuwe projecten gebruiken PokeFM.

## V2.0

**Een grote update is er!** PokeSequencer heeft een nieuwe uitstraling en
krachtige nieuwe instrumenten om muziek mee te maken en uit te voeren.

- De bassynth uitgebreid tot PokeSynth met twee oscillatoren en drie parameterpagina's.
- PokeFM toegevoegd met zes operators, eigen parameterpagina's en import van DX7/Dexed-SysEx.
- Tape Machine, Studio Forge en Ion Console toegevoegd als nieuwe thema's.
- Audioreactieve visualizer-screensaver toegevoegd.
- Opstartanimatie van vier seconden met een geleidelijk verschijnend logo en draaiende leds.
- Meegeleverde voorbeeldprojecten verwijderd.

## V1.75

- Screensaver start na 15 seconden.
- Performance Mode toegevoegd met een vakje per track; tijdens het afspelen
  worden wijzigingen bij de volgende maat toegepast en blijft de screensaver uit.
- Granular uitgebreid met sidechain, langere grains, lagen, ritmepresets,
  samplevoorbeelden, Random flow, Wow & Flutter en Tracking.
- Pianorol verbeterd met noten verwijderen, MIDI-testnoten en 16 stappen per pagina.
- Samplekits 808, Acoustic en Linndrum, eigen kits, clap en effecten per
  drumstem toegevoegd.
- Mute/solo en beatindicatie aan de mixer toegevoegd; volume- en
  drumpitchbediening verbeterd. Audio IN-mute/solo beïnvloedt ook MIDI.
- USB-verbindingsinformatie verbeterd en bevestiging bij Clear Project hersteld.

## V1.64 Beta

- De ingebouwde voorbeeldprojecten verwijderd; het distributiepakket bevat
  DEMO-SONG PANTA in projectslot 1.

## V1.62 Beta

- Granular en Smartbeat blijven op of na de positiemarker; Random is
  uitgeschakeld zolang Smartbeat aanstaat.
- Reset naar eenmalige Normal Play en een NONE-samplekeuze toegevoegd.
- Buffering en klokdriftcorrectie voor USB-meeluisteren verbeterd om gekraak
  te verminderen.

## V1.60 Beta

- Synthwave-screensaver aangepast.

## V1.58 Beta

- Een volumeregelaar voor meeluisteren en dBFS-meter toegevoegd aan de
  hoofdmixer wanneer USB Audio IN is ingeschakeld.

## V1.56 Beta

- Granular size gaat tot één seconde; Position heeft een nauwkeurige,
  versnellende waveform-marker en Smartbeat start direct op de dichtstbijzijnde
  geanalyseerde piek.

## V1.54 Beta

- Granular vernieuwd als waveform-instrument met transportbediening,
  instelbare slices, ritme, Smartbeat, flow, pitch en eigen BPM.
- De granular-track toont de samplenaam in plaats van patroonlengte.
- Het MIDI-trackmenu opnieuw ingedeeld en patroonacties hernoemd.
- Wavetable-samples staan in `samples/wavetable/`; oude locaties blijven leesbaar.
- Projecten en patches staan in `saves/`; oude saves worden eenmalig geïmporteerd.

## V1.52 Beta

- Step Length heet Pattern Length; met B doorloop je de beschikbare lengtes.

## V1.5 Beta

### Toegevoegd

- Vierde vaste granular-track met waveform, BPM-gesynchroniseerde grains,
  pianorol, eigen effecten en WAV/MP3-samples.
- USB-audio opnemen, begin en eind trimmen en opslaan als stereo-WAV met naam.

### Gewijzigd

- De volledige kick is in halve tonen en cents te verschuiven; de duur
  verandert mee.
- Pianorol-testnoten zijn ook tijdens afspelen hoorbaar; gelijke bass-detune
  keert terug naar het schone, gelijklopende geluid.
- Outsequenced!-screensaver aangepast.
- Oudere projecten worden geladen met de nieuwe granular-track ertussen.
- Hoofd-, drum-, bass- en wavetablemenu opnieuw ingedeeld; bass PATCH opent
  de patchbibliotheek. Granular staat in de hoofdmixer.
- Het YouTube-adres van PANTA staat in About.

## V1.16 Beta

### Toegevoegd

- Submenu **MIDI / USB** met optionele USB-audiomonitoring met lage vertraging
  voor geschikte instrumenten, audio-interfaces en microfoons.

### Gewijzigd

- Een ARM64-buildprobleem opgelost waardoor het programma op KNULLI niet kon starten.
- MIDI Clock en de USB-MIDI-verbindingsstatus staan nu in het nieuwe submenu.
- Drumklanken en kickstemming verbeterd; Pad-sample aangepast.
- Mixer, effecten en polyfone Shimmer verbeterd.

## V1.14 Beta

### Toegevoegd

- PANTA-screensaver toegevoegd.

### Gewijzigd

- De delayregelaar **Length** heet nu **Tempo**; de beschikbare waarden en
  werking zijn ongewijzigd.

## V1.12 Beta

### Toegevoegd

- **Clear Pattern** in elk trackmenu, met bevestiging: wist alleen de drumstappen
  of pianorolnoten van de geselecteerde track.
- Gepunteerde delaywaarden (D), zoals 1/8D, en een afzonderlijke Reverb Tail
  voor de lengte van de nagalm. Delay Tail blijft de delayherhalingen regelen.

### Gewijzigd

- De X/Y-bediening komt overeen met de tekst in Tracks. Mute en solo sluiten
  elkaar uit per track.
- De pianorol onthoudt per track de verticale positie tijdens het project en
  toont bij een eerste opening van een geladen track een bestaande noot.
  Stappen en noten hebben afgeronde hoeken.
- De Pad-wavetable heeft een langere uitklank. Het thema Baby blue heet nu
  Baby Blues.
- De effectregelaars zijn overzichtelijker gegroepeerd: de afzonderlijke
  delay- en reverb-Tail staan onder hun eigen effect.

## V1.1 Beta

### Toegevoegd

- Mute en solo voor tracks, met aanduiding in Tracks.
- Een hoofdmixer voor drums, bass en wavetable met niveaumeters.
- Een pad-sample voor de wavetable-synth en apparaatnaam bij de USB-MIDI-status.

### Gewijzigd

- De bassynth gebruikt een blokgolf en een zaagtandgolf met afzonderlijke
  detune; de volumeregelaar verdween uit de bass- en wavetableparameters.
- De cursor volgt tijdens afspelen de zichtbare sequencerpagina; de gekozen
  wavetable-sample verschijnt in de trackbalk.
- Bananarama kreeg de kleuren van de mockups; het eerdere thema heet Radiation.
  De GUI kreeg afgeronde hoeken en consistentere toetsenhulp.
- Screensaverbediening aangepast; Nederlandse-vlagscreensaver verwijderd.

## Tussen V1.01 en V1.1: tussentijdse updates

Deze wijzigingen zijn in de beschikbare geschiedenis niet aan een afzonderlijk
versienummer gekoppeld.

- Nieuwe GUI-stijl volgens de aangeleverde mockups, met batterij en klok op
  alle panelen en een aangepaste pianorolindeling.
- Verbeteringen aan de bereikbaarheid van drumparameters, het contrast in de
  pianorol, de arpeggiatorschakelaar en de plaatsing van trackbalken.
- Kleurthema's en een lo-fi-screensaver toegevoegd; de themakeuze staat in het
  hoofdmenu.
- Delay uitgebreid met tripletwaarden, ping-pong en een begrensde Tail;
  Shimmer-reverb kreeg een helderdere klank.

## V1.01 Beta

### Toegevoegd

- Drie verschillende fabriekssyntheseprofielen voor drumkits; de eerste drie
  kitslots zijn vast en de overige zeven zijn voor gebruikers.
- Batterij- en tijdindicatie.

### Gewijzigd

- Synthwave-screensaver vernieuwd als **Outsequenced!** met pixelart.
- Wavetable-samples en -parameters aangepast; detune en sustain verwijderd uit
  de wavetableparameters.
- Kickpitch en zichtbaarheid van de afspeelpositie verbeterd; de
  arpeggiatorschakelaar vereenvoudigd.

## Tussen V0.90 en V1.01: tussentijdse updates

- Derde vaste track toegevoegd: een achtstemmige wavetable-synth met pianorol,
  eigen effecten, arpeggiator, sidechain en ondersteuning voor eigen WAV's.
  Patches bewaren instellingen en bestandsnaam, niet de sampledata.
- Drum Pitch en Tone fijner instelbaar gemaakt en de toonhoogte van de snare
  verbeterd. Een mixer voor de zes drumstemmen toegevoegd.

## V0.90 Beta

- Arpeggiator voor bass- en MIDI-tracks toegevoegd.
- MIDI-tracks hernoembaar gemaakt; lange namen schuiven door de trackbalk.
- Synthwave-screensaver toegevoegd en de pianorolcursor duidelijker gemaakt.
- Tempo en MIDI Clock direct instelbaar gemaakt met links/rechts in het
  hoofdmenu.

## V0.6

- MIDI Start/Stop en klokuitvoer toegevoegd voor synchronisatie met externe
  apparatuur.
- Pianorollen kregen kopiëren/plakken en optionele ghost notes.
- Bediening op de Anbernic verbeterd, inclusief A/B, Select, nauwkeuriger
  nootlengte en het instellen van rotary-waarden.
- De pianorol kreeg een groter, scrollbaar toonbereik; de drumsequencer kreeg
  een zichtbare afspeelpositie. MIDI-tracks kunnen direct worden toegevoegd.
- Een About-scherm toegevoegd met versie- en makersinformatie.

## V0.30

- Eigen GUI-assets en schakelaars toegepast, inclusief een versieaanduiding.
- Vaste drum- en bastracks, MIDI-tracks en **Clear Project** ingericht.
- Pianorolbewerking en bediening verbeterd; de gevraagde audiobuffer en
  invoerintervallen verkleind om latency te beperken.

## Eerste ontwikkeling: versie niet vastgesteld

- Basisproject voor desktop en Anbernic opgezet met afzonderlijke audio-,
  UI- en hoofdloopbestanden.
- Eerste sequencer met drum- en bassynthese, pianorol, MIDI-tracks, effecten,
  projecten en MIDI-kloksynchronisatie ontwikkeld.

Een release **V0.1** of andere tussenliggende versies zijn in de beschikbare
geschiedenis niet bevestigd. Daarom zijn hiervoor geen wijzigingen of
releasedata verzonnen.
