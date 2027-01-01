# Alex Movie Production

A free-first filmmaking dashboard and curated directory of AI and open-source production tools.

## Current phase
Phase 1: static GitHub Pages dashboard with:
- searchable and filterable filmmaking tools library
- production workflow overview
- free/open-source/free-tier labels
- practical notes about local hardware, quotas, licenses and consent

## Important architecture note
GitHub Pages serves static files. It cannot run GPU-heavy video-generation models or host private API keys. The dashboard links to official projects and model hubs. Actual AI generation requires a compatible local computer or a separately configured compute service. Free cloud demos may have quotas, queues or sleeping instances.

## Publish with GitHub Pages
1. Open repository Settings → Pages.
2. Under Build and deployment, choose Deploy from a branch.
3. Select branch `main` and folder `/(root)`, then Save.
4. Wait for the Pages deployment to finish.

## Roadmap
- Phase 1: Dashboard and tools library.
- Phase 2: Film project workspace (project, screenplay, scenes, shot list, characters and asset notes).
- Phase 3: Production boards for video, voice, music, animation and editing.
- Phase 4: Optional integrations with locally hosted/open model workflows.
- Phase 5: Exportable production package and collaboration features.

## License
The dashboard source can be reused and modified. Third-party tools and models retain their own licenses and terms. Verify those terms before commercial use.
