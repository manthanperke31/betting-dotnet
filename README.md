# Sportsbook payout check (Windows .NET, C#)

Confirms the account holder before paying out winnings. This repo is the Windows .NET version (C#).

A selfie is matched to the registration photo whenever a payout crosses the review limit.

I used the FaceOnLive SDK for detection and matching. The engine settings are in its own docs.

## Getting started

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

Keep the engine files next to the built executable, or the service can't find them.

## Going further

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

This is example code, not production. Tune the thresholds before shipping.
