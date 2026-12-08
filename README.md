# WhatsApp Message Automation Prototype

[🇺🇸 English](README.md) | [🇧🇷 Português](README.pt-BR.md)

A legacy Python desktop prototype that stores contact records locally and prepares personalized WhatsApp messages through the WhatsApp Web browser workflow.

## Features found in the source

- Tkinter form for entering a contact name and phone number
- SQLite database for local contact records
- Uses PyWhatKit to initiate WhatsApp Web message composition
- Uses keyboard automation to close the browser tab after the send workflow

## Technologies

- Python 3.9+
- Tkinter and SQLite (Python standard library)
- PyWhatKit
- keyboard

## Dependencies

```bash
python -m pip install pywhatkit keyboard
```

## Privacy and responsible messaging

This is a legacy prototype, not an official WhatsApp API integration. Use only with contacts who have explicitly opted in to receive messages. Respect applicable messaging rules, avoid unsolicited/bulk messaging, and protect the local SQLite contact database. Do not commit real contact records to Git.

## Status

The source requires WhatsApp Web to be open in a browser and depends on browser/UI automation. It has not been verified against current WhatsApp behavior and is not production-ready.

## License

No explicit project license is currently documented.
