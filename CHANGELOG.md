# Changelog

## Unreleased

- Added 50 Brazilian Portuguese cards with audio: weekdays, family and everyday picture cues (Twemoji by Twitter and contributors, CC BY 4.0), verbs, here, and counting.
- Added basic Spanish family-member nouns with pronunciation audio.
- Removed the standalone Spanish image colors deck; color cards remain covered by adjectives, with blue/yellow still in the mixed image noun deck.
- Added 30 Spanish body-part nouns to the translation noun deck and image noun deck, including pronunciation audio and simple no-text image cards.
- Added Spanish cards for `to break / to break oneself`, `pain`, and `painful`, plus practical break-related phrases, including pronunciation audio.
- Added a Spanish image color deck with simple square color cards, plus two color cards in the mixed image noun deck.
- Added 11 Spanish color adjectives with pronunciation audio to the adjectives deck.
- Added `playground` to the shared noun seed list, Spanish noun deck, and Spanish image noun deck.
- Moved the Spanish image prompt manifest into `spanish/images/` so generation metadata lives with generated images instead of deck CSVs.
- Hardened `scripts/sync_to_anki.py` to remove accidental `Front`/`Back` header notes and normalize stale note fronts with old trailing parentheticals when syncing current CSV rows.
- Added three Spanish image noun cards for water, bathroom, and table, including generated flashcard images.
- Added a local `scripts/sync_to_anki.py` workflow that syncs Spanish CSV decks and referenced audio/image media into Anki via AnkiConnect, with dry-run, optional direct media copy, note upserts, and AnkiWeb sync trigger support.
