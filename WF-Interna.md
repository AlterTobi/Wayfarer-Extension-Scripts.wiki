#XMLHttpRequest

Prefix: <https://wayfarer.nianticlabs.com/api/v1/vault/>
| URI | Typ | Beschreibung | WF | WFES? |
|-----|-----|--------------|---|----|
| home | GET | Startseite || 0.1 |
| review | GET | Bewertungskandidat || 0.2 |
| review | POST | Bewertungsergebnis || 0.2 |
| skip | POST | review übersprungen || 0.2 |
| manage | GET | Nomination List || 0.4 |
| manage/detail | POST | Nomination Details || 0.4 |
| profile | GET | Nutzerdaten || 0.3 |
| settings | GET/POST | Einstellungen |||
| properties | GET | |||
| criteria | GET | Wayspot Kriterien (Hilfe) |||
| messages?language=XX | GET | text strings in language XX || 0.7 |
| manage/appeal | POST | Appeal Details | 4.4 | 0.9 |
| manage/hold | POST | ID | 4.7 | |

# data and fields
## manage/detail, since 4.7
`appealNotes: ""`
`canAppeal: false`
`canHold: false`
`canReleaseHold: true`
