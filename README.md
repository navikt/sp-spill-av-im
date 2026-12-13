Spill av inntektsmelding
========================

Tar vare på alle inntektsmeldinger som kommer inn, og spiller dem av på nytt når Spleis ber om det.

Imaget heter `sp-spill-av-im` som repoet, men Nais-applikasjonen heter av historiske grunner `spill-av-im` og ikke `sp-spill-av-im`.

## Hva appen gjør

- Lagrer alle inntektsmeldinger og holder rede på om Spleis har håndtert dem. Det er Spleis som avgjør om en inntektsmelding er håndtert.
- Når Spleis trenger inntektsmelding for en vedtaksperiode, finner appen de uhåndterte inntektsmeldingene fra samme arbeidsgiver som passer til perioden, og sender dem til Spleis på nytt.
- I dev sletter appen personer når testdata ryddes bort.

## Integrasjoner

- **Mottar** inntektsmeldinger fra Spedisjon og meldinger fra Spleis om håndterte inntektsmeldinger og om behov for å spille av inntektsmeldinger, på rapiden.
- **Sender** inntektsmeldingene som skal spilles av, til Spleis på rapiden.

# Henvendelser
Spørsmål knyttet til koden eller prosjektet kan stilles som issues her på GitHub.

## For NAV-ansatte
Interne henvendelser kan sendes via Slack i kanalen #sykepenger-værsågod.
