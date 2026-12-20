# Solo Leveling

Run `python assistant.py` from this directory. The app uses the Python standard library and reads `GEMINI_API_KEY` from the environment. Keep the key on the server. The chat page and health endpoint work without a key, but generating answers requires one.

| Path | Use |
| --- | --- |
| `/` | Open the Arabic chat interface |
| `/health` | Check the service and whether a key is configured |
| `/chat` | Submit a message by POST |

The local server listens on `127.0.0.1:8000`. Set `HOST` and `PORT` for a custom binding. For a managed container that requires an external bind address, set `HOST=0.0.0.0` in the service environment. Set `ENABLE_SEARCH=0` to disable search. See [the main setup guide](../README.md#getting-started).
