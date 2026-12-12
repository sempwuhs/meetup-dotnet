# marketplace meetup check for Windows .NET

Lets two people confirm each other before a sale meetup. Built for Windows .NET in C#.

Each party verifies a selfie in-app so both know the other matches their profile photo.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Running it

1. Start the recognition service on port 8092.
2. Point `Reference:ImagePath` at a reference photo in `appsettings.json`, or set `Reference__ImagePath`.
3. Run `dotnet run` and open the URL it prints.

## Files

- `Check.csproj`
- `Program.cs`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

Keep the engine files next to the built executable, or the service can't find them.

## Related

A fuller orchestrated version (doc scan, match, liveness) is at https://github.com/faceonlive/idv-agent.

This is example code, not production. Tune the thresholds before shipping.
