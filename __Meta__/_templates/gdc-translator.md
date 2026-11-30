Ejemplo de translator de Zotero para crear referencias de una charla en la página de la GDC:

```js
{
    "translatorID": "ab12cd34-5678-abcd-ef01-gdcvalut0001",
    "label": "GDCVault",
    "creator": "Custom Developer",
    "target": "^https?://(www\\.)?gdcvault\\.com/play/\\d+/",
    "minVersion": "5.0",
    "maxVersion": "",
    "priority": 100,
    "inRepository": false,
    "translatorType": 4,
    "browserSupport": "gcsibv",
    "lastUpdated": "2026-10-20 17:15:00"
}

function detectWeb(doc, url) {
    // Only target individual presentation pages
    if (url.includes('/play/')) {
        return "videoRecording";
    }
}

function doWeb(doc, url) {
    let item = new Zotero.Item("videoRecording");
    item.url = url;
    
    // 1. Scrape Title
    let titleEl = doc.querySelector('.video-title, h1, #video_title');
    item.title = titleEl ? titleEl.textContent.trim() : doc.title.replace("GDC Vault - ", "");

    // 2. Scrape Presenters/Speakers
    let speakerEl = doc.querySelectorAll('dl.player-info>dd');
    if (speakerEl) {
        let speakers = speakerEl[1].textContent.split(",");
        for (let speaker of speakers) {
            let name = speaker.trim();
            if (name) {
                item.creators.push(Zotero.Utilities.cleanAuthor(name, "presenter"));
            }
        }
    }

    // 3. Scrape Abstract/Description
    let descEl = doc.querySelectorAll('dl.overview-section dd>p');
    if (descEl) {
        item.abstractNote = descEl[1].textContent.trim();
    }

    // 4. Set Publisher info
    item.publisher = "GDC Vault";
    item.studio = "Game Developers Conference";

    // 5. Try to capture date/year from the event title
    let eventEl = doc.querySelector('#tags>li');
    if (eventEl) {
        item.runningTime = eventEl.textContent.trim(); // use runningTime or extra for event tracking
        let match = eventEl.textContent.match(/\b(19\d\d|20\d\d)\b/);
        if (match) item.date = match[1];
    }

    item.complete();
}

```
