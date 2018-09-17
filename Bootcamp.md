# Taskboard

## Lernziele

- Fundierte Kenntnisse der relevanten Konzepte und Begriffe in Angular
- Umstieg von JS auf TS
- Umsetzung eines Taskboards
- Testing mit Angular
- Kennenlernen von REST

## Tag 1

### Selbststudium

|     | Video                                                                                                                   |
| --- | ----------------------------------------------------------------------------------------------------------------------- |
| 1   | [Angular 2 Dependency Injection (DI) Explained](https://egghead.io/courses/angular-2-dependency-injection-di-explained) |
| 2   | [Understand Angular 2 Directives](https://egghead.io/courses/understand-angular-2-directives-in-depth)                  |
| 3   | [Introduction to Reactive Programming](https://egghead.io/courses/introduction-to-reactive-programming)                 |

### Voraussetzung

Bitte stelle sicher, dass die
[Bootcamp-API](https://github.com/ui-bootcamp/bootcamp-api) installiert ist und
jederzeit gestartet werden kann.

### Projekt konfigurieren

Erzeuge für den Chat eine neue Angular-Anwendung mit de CLI.

```bash
# Erzeugt ein Angular Projekt
# - Element-Prefixes = tb
# - Preprocessor = scss
ng new taskboard --prefix tb --style scss
```

Anschließend erstellst du unter https://github.com/ui-bootcamp ein neues
Repository.
Verwende hierbei bitte folgende Namens-Konvention, damit dein Coach das Projekt
schnell finden kann:
`[griechischer_buchstabe_deines_kurses]-[dein_vorname]-[chat]`

Verknüpfe anschließend das Repository mit deiner Angular-Anwendung und führe
einen initialen _Push_ aus.

```bash
# Remote hinzufügen
git remote add origin https://github.com/ui-bootcamp/[griechischer_buchstabe_deines_kurses]-[dein_vorname]-[taskboard].git

# Initialer Push
git push --set-upstream origin master
```

#### Hinweis - Wann mache ich einen Commit?

Oft fällt ist es zu Beginn nicht immer einfach den Zeitpunkt zu bestimmen, wann
ein Commit im Repository erzeugt wird.
Eine Faustregel besagt, dass nach jedem Feature ein solcher Commit erfolgt.
Ein _Feature_ ist beispielsweise:

- Task kan visualisiert werden
- Tasks werden in einer Liste angezeigt
- Ein Task kann von Liste `ToDo` in Liste `Doing` verschoben werden.

> **Versuche** in dieser Übung ein Gespür für den _Commit_ von Änderungen zu
> bekommen. 🎓

> **Übrigens** Du solltest mindestens einmal pro Tag pushen, um deine Arbeit
> zu sichern. 📑

#### Style Guides & Linting Regeln

**1.** Updated zunächst eure Linting Styles nach [folgender Anleitung](https://github.com/ui-bootcamp/guidelines-and-conventions/blob/master/linting/README.md)

**2.** Haltet euch an die `Frontend Guidelines` und `Git Commit Styles`: https://github.com/ui-bootcamp/guidelines-and-conventions

### Akzeptanzkriterien

| Taskboard                                                                                                                              |
| -------------------------------------------------------------------------------------------------------------------------------------- |
| Wenn das Taskboard geöffnet wird, kann ein einzelner Task angelegt werden                                                              |
| Wenn ein Task angelegt wurde, wird er in einer Liste mit dem Titel _ToDo_ angezeigt.                                                   |
| Wenn sich ein Task in der _ToDo_ befindet, kann dieser mit einem Klick gelöscht werden.                                                |
| Wenn die Startseite geöffnet wird und der _Benutzername_ gespeichert ist, wird der Nutzer automatisch in den Chat-Room weitergeleitet. |

### Technische Hinweise

- Zum Laden, Anlegen und Löschen von Tasks kann ein In-Memory `Service` eingesetzt werden
- Die Funktionalität des Taskboards wird in einem eigenen Modul implementiert.
- Komponenten kommunizieren durch `@Input`- und `@Output`-Bindings miteinander.

![Taskboard Grundausbau - Schritt 1](./assets/taskboard.001.jpeg)

## Tag 2

### Akzeptanzkriterien

| Taskboard                                                                                                             |
| --------------------------------------------------------------------------------------------------------------------- |
| Wenn ein Task angelegt wurde, wird er gespeichert.                                                                    |
| Wenn das Taskboard nach dem Schließen des Browser erneut geöffnet wird, wird der angelegte Task nachwievor angezeigt. |
| Wenn ein Task in Bearbeitung ist, soll dieser in der Liste `Doing` angezeigt werden.                                  |
| Wenn ein Task in Bearbeitung ist, soll dieser nicht mehr in der Liste `ToDo` angezeigt werden.                        |
| Wenn ein Task in Abgeschlossen ist, soll dieser nicht mehr in der Liste `Done` angezeigt werden.                      |
| Ein Task wird immer nur in einer Liste angezeigt.                                                                     |

### Technische Hinweise

- Zum Laden, Anlegen und Löschen von Tasks wird die [Bootcamp-API](https://github.com/ui-bootcamp/bootcamp-api) genutzt.
- Die API wird durch einen Angular Service angesprochen, der den HttpClient nutzt.
- Der zuvor geschriebene In-Memory Service und der Http Service haben die gleiche API.
- Http- und In-Memory-Service sollen sich im IoC-Container einfach austauschen lassen.

![Taskboard Grundausbau - Schritt 2](./assets/taskboard.002.jpeg)

##### Weitere Informationen zur Server-Kommunikation

- `REST`: [**Re**presentational **S**tate **T**ransfer](https://de.wikipedia.org/wiki/Representational_State_Transfer)
- `CRUD`: [**C**REATE, **R**EAD, **U**PDATE, **D**ELETE](https://de.wikipedia.org/wiki/CRUD)
- `SOP`: [**S**ame **O**rigin **P**olicy](https://de.wikipedia.org/wiki/Same-Origin-Policy)
- `CORS`: [**C**ross **O**rigin **R**esource **S**haring](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS)

## Tag 3

Heute wirst du Unit- und Integrationstests schreiben.
Nutze zur Formulierung der Tests die Akzeptanzkriterien aus den Vortagen.
Mit den Tests wirst du die implementierte Fachlichkeit nachweisen.

### Technische Hinweise

Die folgende Liste zeigt, welche Techniken bei den Tests zum Einsatz kommen.

- Component Unit Test
  - @Input
  - @Output (jasmine spy)
- Component Shallow Test
- Service Unit Test
- Service Integration Test mit MockBackend

- Dokumentation: [Angular's Test Guide](https://angular.io/guide/testing)
- Beispiele: [GitHub Repository](https://github.com/ng-practice/mainz-2017-10-17/tree/master/src/app/book)
  - Die Tests befinden sich in den jeweiligen spec-Dateien (siehe `*.spec.ts`).

## Tag 4 & 5

Du wirst mit hoher Wahrscheinlichkeit noch weitere Tests vom Vortag implementieren.

### Akzeptanzkriterien

| Duplikate erkennen                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Wenn ein Nutzer den Text eines neuen Tasks eingibt, werden in Echtzeit alle besehenden Tasks optisch hervorgehoben, die den gleichen Text haben. |
| Wenn die Erkennung von Duplikaten ausgelöst wird, sollen Groß- /Kleinschreibung **nicht** berücksichtigt werden.                                 |
| Wenn die Erkennung von Duplikaten ausgelöst wird, reicht eine Teilübereinstimmnug des Textes, um den jeweiligen Task optisch hervorzuheben.      |

| Favoriten                                                                                                |
| -------------------------------------------------------------------------------------------------------- |
| Wenn ein Task in der Liste `ToDo` oder `Doing` steht, kann dieser als Favorit gekennzeichnet werden.     |
| Wenn ein Task als Favorit gekennzeichnet ist, wird dieser optisch hervorgehoben.                         |
| Wenn ein Tasks als Favorit gekennzeichnet ist, kann mit einem Klick der Favoritenstatus entzogen werden. |

| Task bearbeiten                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------- |
| Wenn ein auf einem Task ein Doppelklick ausgeführt wird, kann der Text des Tasks bearbeitet werden.               |
| Wenn ein Task bearbeitet wird, kann der neue Text gespeichert werden.                                             |
| Wenn ein Task bearbeitet wird, und dessen neuer Text gespeichert wird, wird der Editiermodus automatisch beendet. |

### Technische Hinweise

- Schreibe für wenigstens **vier** Akzeptanzkriterien deiner Wahl Unit-Tests.
- **Bonus** Schreibe für ein Akzeptanzkriterium einen UI-Test.

### Weiterführendes Material

Links zu weiterführenden Infos bzw zur Wiederholung:

- [Angular Test Bed](https://codecraft.tv/courses/angular/unit-testing/angular-test-bed/)
- Egghead: [Intro to Angular 2 Forms](https://egghead.io/courses/intro-to-angular-2-forms)

## Diese Fragen solltest du beantworten können

- Was ist `Angular` und wo hilft es uns?
- Was ist `Angular CLI`
- Welche Arbeit nimmt uns `Angular CLI` ab?
- Was ist eine `Component`?
- Was ist eine `Directive`?
- Welche Arten von `Directives` gibt es?
- Was sind `Lifecycle Hooks`?
- Was ist `NgModule`?
- Was ist `Bootstrap` im NgModule?
- Was ist eine `Pipe`?
- Was macht die `async` Pipe?
- Was ist ein `Service`?
- Was ist `Dependency Injection`?
- Was ist ein `Local Singleton`?
- Wofür brauche ich das `providers Array`?
- Was ist der `Router`?
- Was sind `Router Guards`?
- Was ist ein `@Input`?
- Was ist ein `@Output`?
- Was ist `Event bzw. Property Binding`?
- Was ist der Unterschied zwischen `propertyName="..."` und `[propertyName]="..."`?
- Welche Arten von `Tests` gibt es in Angular?
- Was ist `HTTP`?
- Was ist `SOP`?
- Was ist `CORS`?
- Was ist `REST`?
- Was ist `Reactive Programming`?
- Was ist ein `Observer`?
- Was ist ein `Observable`?
- Was ist ein `Subject`?
- Was ist `AOT`?
- Was ist `JIT`?
- Was sind `Decorators`?
