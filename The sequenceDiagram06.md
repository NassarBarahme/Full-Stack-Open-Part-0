sequenceDiagram
    participant browser
    participant server

    Note right of browser: User writes a note and clicks Save<br/>JS intercepts submission (preventDefault)

    browser->>browser: JS adds the new note to the list<br/>and re-renders notes on the page

    browser->>server: POST https://studies.cs.helsinki.fi/exampleapp/new_note_spa
    activate server
    server-->>browser: Status 201 Created
    deactivate server

    Note right of browser: Page does NOT reload<br/>Browser stays on the same page<br/>No further requests are made
