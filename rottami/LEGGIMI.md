# Rottami (prototipo 2D)

Mech di lamiera nella discarica del deserto. Spari ai pezzi degli altri, li fai cadere e li monti addosso a te. L'ultimo in piedi vince il round.

Per giocare apri `rottami/index.html` in Chrome, Edge o Firefox su PC. Non serve installare niente.

## Regole in breve
- Ogni mech ha 5 parti: testa, braccio sx, braccio dx, gambe e nucleo (torso).
- Il lato da cui arriva il colpo decide quale parte prende: davanti testa o nucleo, ai lati le braccia, dietro le gambe.
- Una parte a zero si stacca e cade a terra. Se ci stai sopra e tieni premuto MONTA, la monti. Se il nucleo va a zero sei rottamato.
- Ogni nucleo ha un peso massimo: se lo superi rallenti.
- Ogni tanto piovono rifornimenti. Dopo 55 secondi la tempesta di sabbia stringe l'arena.

## I mech
| Mech | Abilità | Passivo |
|---|---|---|
| Gazza (ladra veloce) | Rampino: tira a sé un pezzo, o lo strappa a un nemico se è già rovinato | monta in un attimo |
| Incudine (carro armato) | Scudo frontale per 2,5 s, ma intanto non spara | pezzi +30% vita |
| Calamita (controllo) | Impulso: stacca i pezzi rovinati dei nemici vicini | i pezzi a terra scivolano verso di lei |

## Comandi
- Tastiera + mouse: WASD per muoverti, il mouse per mirare, clic sinistro e destro per le due braccia, E per montare, Spazio per l'abilità.
- Frecce (mira automatica): le frecce per muoverti, `,` e `.` per le braccia, `-` per montare, Shift destro per l'abilità.
- Controller: stick sinistro per muoverti, stick destro per mirare, LT e RT per le braccia, A per montare, X per l'abilità, START per la pausa.
- In ogni modalità: Esc per la pausa, M per l'audio.

## Prossimi passi
- Più nuclei (Saldatrice, Scintilla, Rottame) e più pezzi.
- Più arene.
- Se la meccanica regge: porting in 3D su Godot (PC e console).
