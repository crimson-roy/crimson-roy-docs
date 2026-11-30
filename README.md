# Crimson Roy Project Documentation

This repository is the documentation hub for projects maintained by **crimson-roy**. It records verified project information, current repository state, development direction, and explicitly labelled plans.

## Documentation policy

This documentation is based on the current public repositories and available project notes. Completed features, active prototypes, experiments, and future plans are kept distinct. No unreleased feature is presented as complete.

## Projects

### Ari

Ari is a Windows-focused personal assistant and development workspace. Its current workspace includes assistant instructions, Windows and developer-tool integrations, browser-assisted workflows, and practical automation components.

The workspace also includes a dependency-aware Python task scheduler. It validates duplicate IDs, missing dependencies, cycles, worker counts, and task durations, and produces a minimum-makespan schedule with task timings for the schedules represented by its exhaustive search.

The public profile README describes Ari Desktop, Ari Web, and the planned mobile direction. Detailed implementation information should be added here only when it is verified from the relevant source repository or project notes.

### Zorex Bot

Repository: [crimson-roy/zorex-bot](https://github.com/crimson-roy/zorex-bot)

Zorex is a modular WhatsApp automation platform built with Node.js and Baileys. Its public README describes conversational AI orchestration, a persistent virtual economy, community tools, games, collectibles, media utilities, and an experimental WhatsApp-native video editing pipeline.

The documented design principle is that AI may automate actions a user is already allowed to perform, while normal validation and permission rules remain in force. The project also documents editor workflows, queue-related functionality, moderation considerations, and the fact that Baileys is an unofficial WhatsApp Web library.

Zorex is not affiliated with or endorsed by WhatsApp or Meta. Deployers are responsible for applicable platform rules, laws, consent, privacy, and community standards.

### Racing Life

Repository: [crimson-roy/racing-life](https://github.com/crimson-roy/racing-life)

Racing Life is an open-source racing and life-simulation project in active development. Its public README describes a prototype-first workflow: gameplay systems are tested in 2D with Phaser before being migrated into a larger 3D experience using Three.js.

Documented 2D prototypes include multiple race maps, AI-controlled racers, lap and finish logic, vehicle controls, race-state and finish-order tracking, a garage, vehicle selection, performance stats, and career data such as money, trust, reputation, season/week progression, and race history.

Documented 3D work includes a home/lobby scene, character and vehicle presentation, orbit-camera controls, lighting and environment setup, an emote wheel, early Free Roam gameplay, player/vehicle interaction experiments, and 3D world, building, and vehicle assets.

The stated direction is to migrate tested 2D logic into the 3D environment and unify racing, career progression, garage systems, vehicles, characters, and free-roam gameplay. The project is explicitly a work in progress.

### Zorex Upscaler

Repository: [crimson-roy/zorex-upscaler](https://github.com/crimson-roy/zorex-upscaler)

This repository is part of the public Zorex project list. Detailed documentation will be added after its source and README are reviewed directly.

## Current update

- `crimson-roy/crimson-roy` is the public profile and portfolio repository.
- `crimson-roy/zorex-bot` is the public Zorex repository.
- `crimson-roy/racing-life` is currently a private repository, according to GitHub repository metadata.
- `crimson-roy/zorex-upscaler` is publicly listed on the account, while its detailed README information is not being assumed here.
- Ari Web and the Ari mobile app are described as directions or plans, not as completed products.
- GPU/cloud compute access is an ongoing development need; no GPU grant or provider approval is claimed here.

## Verification standard

When adding documentation:

1. Check the relevant GitHub repository, source, README, and notes.
2. Label prototypes and planned features accurately.
3. Avoid claiming users, revenue, integrations, model training, or production readiness without evidence.
4. Keep credentials, tokens, cookies, and private data out of documentation.

## Related links

- [Portfolio profile](https://github.com/crimson-roy/crimson-roy)
- [Zorex Bot](https://github.com/crimson-roy/zorex-bot)
- [Racing Life](https://github.com/crimson-roy/racing-life)
- [Zorex Upscaler](https://github.com/crimson-roy/zorex-upscaler)