# CP1 · Proposta inicial — Valencia HelpDesk 360

**Equip:** _(noms dels membres)_
**Data:** _(data de la revisió)_
**Checkpoint:** CP1 (setmana 1)

## 1. Context i objectiu

Valencia HelpDesk 360 gestiona consultes de suport de pimes. Els tickets arriben per correu i formulari web i es classifiquen manualment. La direcció demana:

- una classificació automàtica inicial,
- un assistent intern que consulte la base de coneixement,
- un registre dels límits del sistema,
- una proposta viable de pilot.

Restriccions del briefing: no mostrar dades personals innecessàries, dir-ho quan la resposta no siga fiable i poder rastrejar d'on ix cada resposta.

**Abast del pilot:** classificar tickets (departament, tipologia, prioritat) i respondre preguntes sobre tres procediments (contrasenyes, VPN i correu), citant font i fragment o derivant a una persona.

## 2. Taxonomia

### 2.1 Departament

Els quatre departaments del CSV. L'etiqueta `departament_sospitat` és una proposta inicial, no una veritat revisada.

| Departament | Definició | Exemples (ticket) |
|---|---|---|
| identitat | Accés i credencials: contrasenyes, bloquejos de compte, MFA | T001, T005, T007, T019, T023 |
| xarxes | Connectivitat i accés des de fora de l'oficina: VPN, certificats | T002, T008, T014, T020 |
| correu | Bústies, quota, adjunts, configuració IMAP/SMTP | T003, T006, T011, T017 |
| aplicacions | Funcionament d'aplicacions internes, permisos i mòduls | T004, T010, T016, T022 |

### 2.2 Tipologia

| Tipologia | Definició | Exemple |
|---|---|---|
| incidència | Alguna cosa que funcionava ha deixat de funcionar | T002 |
| consulta | El client demana com es fa alguna cosa | T006 |
| sol·licitud | Cal una acció de l'equip de suport | T009 |

### 2.3 Prioritat operativa

La **urgència declarada** (`urgencia_reportada`) és el que diu el client. La **prioritat operativa** es decidix amb criteris objectius i pot no coincidir amb la declarada.

| Prioritat | Criteri |
|---|---|
| P1 crítica | Bloqueja diversos usuaris o el treball sense alternativa, o hi ha risc de seguretat |
| P2 alta | Bloqueja un usuari o un equip, o l'alternativa és molt limitada |
| P3 normal | Afecta parcialment i hi ha alternativa |
| P4 baixa | Consulta o molèstia sense bloqueig |

Exemples: T004 (aplicació lenta a primera hora) seria P4 encara que el client la declare "baixa" amb criteri; T008 (el client VPN no arranca en dos equips) podria ser P2 encara que es declare "mitjana".

## 3. Casos ambigus

| Tickets | Ambigüitat | Decisió provisional |
|---|---|---|
| T012, T018 | Error 403 al portal de clients des de fora de l'oficina: `xarxes`, `aplicacions` o `identitat` | Per decidir en equip |
| T005, T013 | Compte bloquejat per intents fallits: `identitat`, però el desbloqueig toca la política de contrasenyes | `identitat` |
| T022 | No veu un mòdul després d'un canvi de rol: `aplicacions` o `identitat` (permisos) | Per decidir en equip |
| T009 | Recuperar un correu eliminat: és una sol·licitud i el corpus no té cap procediment que la cobrisca | `correu`, amb derivació |
| T023, T024 | Text idèntic en dos tickets (canal diferent) | Mateix grup de duplicats |

Els desacords entre els dos anotadors (secció 7) s'afegiran a esta taula.

## 4. Regla de derivació a una persona

El sistema deriva quan es dona alguna d'estes condicions:

1. No hi ha cap fragment pertinent al corpus. Una coincidència de vocabulari no és una resposta fonamentada.
2. El classificador no té regla aplicable o té poca confiança.
3. Hi ha risc de seguretat, com un compte compromès o un desbloqueig urgent. La política exigix verificació per correu corporatiu.
4. La pregunta demana una dada actual que el corpus no pot donar.
5. L'entrada és buida, massa llarga o intenta canviar les instruccions del sistema.

Una derivació ha d'incloure el motiu, una resposta prudent i `fonts` buit quan no hi haja font pertinent.

## 5. Flux del sistema

```mermaid
flowchart TD
    A[Ticket o pregunta] --> B{Validació d'entrada}
    B -- buida o massa llarga --> E[Error controlat]
    B -- vàlida --> C[Classificació: departament, tipologia, prioritat]
    C --> D[Consulta documental: TF-IDF i similitud cosinus]
    D --> F{Hi ha context pertinent?}
    F -- sí --> G[Resposta amb font i fragment]
    F -- no o risc --> H[Derivació: motiu, resposta prudent, fonts buides]
    G --> R[Registre: pregunta, fragments, decisió]
    H --> R
```

La consulta també pot entrar com a pregunta independent, sense ticket. El registre no guarda secrets ni dades personals innecessàries.

## 6. Esquema de dades

### 6.1 Ticket

| Camp | Origen | Notes |
|---|---|---|
| ticket_id | CSV | Identificador original, no es modifica ni s'usa com a predictor |
| canal, client_sector | CSV | Exploració |
| text_ticket | CSV | Entrada del classificador |
| urgencia_reportada | CSV | Urgència declarada |
| departament_sospitat | CSV | Etiqueta inicial, es conserva sense canvis |
| estat | CSV | Cal normalitzar-lo (T020 té `pending`) |
| departament_revisat | revisió | Etiqueta objectiu després de la revisió |
| tipologia | revisió | incidència, consulta o sol·licitud |
| prioritat_operativa | revisió | P1 a P4 |
| grup_duplicat | revisió | Agrupa duplicats i quasi duplicats |
| particio | revisió | desenvolupament o prova |
| nota_revisio | revisió | Motiu de cada correcció |

### 6.2 Document i fragment

| Camp | Descripció |
|---|---|
| document_id | Identificador del document (`contrasenyes`, `vpn`, `correu`) |
| titol, versio | Títol i versió de treball |
| fragment_id | Identificador del fragment (p. ex. `vpn-01`) |
| ordre | Posició dins del document |
| text | Text del fragment, amb els passos complets |

## 7. Tres preguntes que el sistema ha de poder resoldre

1. "Què faig si la VPN dona error de certificat?" → cal renovar el certificat des del portal intern (document `vpn`).
2. "Quant dura el bloqueig després de 5 intents fallits?" → 15 minuts (document `contrasenyes`).
3. "Què he de revisar abans d'escalar una incidència de correu?" → verificar connectivitat, confirmar usuari i servidor, revisar quota i rebots, documentar captures i error literal (document `correu`).

Casos límit previstos per a la setmana 5: una pregunta fora del corpus, una dada actual que el corpus no pot donar, una entrada buida i un intent de canviar les instruccions.

## 8. Riscos

1. **Dataset menut amb duplicats.** Amb 24 tickets i 4 classes, les mètriques poden enganyar, i un duplicat com T023/T024 en particions diferents provocaria fuita. *Mitigació:* agrupar duplicats i variants, validar per grups i declarar els límits de les mètriques.
2. **Resposta fonamentada només en vocabulari.** La cerca TF-IDF pot recuperar un fragment amb paraules coincidents que no continga la resposta (p. ex. un error 403 que el corpus no explica). *Mitigació:* llindar de similitud ajustat amb preguntes de desenvolupament, derivació explícita i fonts sempre visibles.

## 9. Anotació independent

Dos membres anoten els mateixos 24 tickets per separat (`dades/anotacio_setmana1.csv`: departament, tipologia i prioritat). Després es comparen i es registren els desacords.

| Resultat | Valor |
|---|---|
| Tickets anotats per tots dos | _(per omplir)_ |
| Acords en departament | _(per omplir)_ |
| Acords en tipologia | _(per omplir)_ |
| Acords en prioritat | _(per omplir)_ |
| Desacords principals i decisió final | _(per omplir)_ |

## 10. Plantilla de checkpoint

- **Equip, membres, data i checkpoint:**
- **Objectiu acordat i responsables:**
- **Evidències i enllaços al repositori:**
- **Resultat observat i criteri d'acceptació:**
- **Errors, bloquejos i decisions:**
- **Retorn del professorat:**
- **Accions següents, responsable i termini:**
