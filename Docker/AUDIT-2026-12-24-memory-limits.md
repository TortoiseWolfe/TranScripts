# Docker audit: memory limits, 24 December 2026

**Rule MEMORY_LIMIT (new, not from Bret Fisher's talks):** every Compose service sets `mem_limit` or `deploy.resources.limits.memory`. See section 8 of `Docker_Edited/DOCKER_SYSTEM_PROMPT.md` in the TranScripts repo. A service with no limit is a **MED** finding: it can take the whole machine.

**Scope:** repos not archived and pushed to since 24 December 2025, on the two personal GitHub accounts. **Method:** every Compose file read from the default branch and parsed; services counted, not files. Before any of today's fixes.

| | Repos | Compose files | Services | With a limit | Without |
|---|---|---|---|---|---|
| All active repos | 54 | 105 | 398 | 98 | 300 |
| Public ones only | 34 | 69 | 242 | 39 | 203 |

## Per repo (public repos)

Private repos are counted in the totals above; their table is kept in a private repo.

| Repo | With a limit | Files with a service that has none |
|---|---|---|
| TortoiseWolfe/TurtleWolfe | 0 of 21 | `docker-compose.yml`: turtlewolfe, turtlewolfe-prod, supabase-db, supabase-kong, supabase-auth, supabase-rest, supabase-realtime, supabase-storage, supabase-meta, supabase-studio, supabase-mail<br>`docker/docker-compose.e2e.yml`: turtlewolfe, e2e-tests, e2e-ui<br>`docs/design/wireframes/docker-compose.yml`: viewer, review<br>`stream/alerts/docker-compose.yml`: dev, twitch<br>`stream/can-we-build-it/compose.yaml`: test, check, blender |
| TortoiseWolfe/OpenScenic | 0 of 17 | `docker-compose.yml`: scripthammer, builder, supabase-db, supabase-kong, supabase-auth, supabase-rest, supabase-realtime, supabase-storage, supabase-edge-runtime, supabase-meta, supabase-studio, supabase-mail, speckit, dotnet-messaging<br>`docker/docker-compose.e2e.yml`: scripthammer, e2e-tests, e2e-ui |
| TortoiseWolfe/ScriptHammer | 0 of 17 | `docker-compose.yml`: scripthammer, builder, supabase-db, supabase-kong, supabase-auth, supabase-rest, supabase-realtime, supabase-storage, supabase-edge-runtime, supabase-meta, supabase-studio, supabase-mail, speckit, dotnet-messaging<br>`docker/docker-compose.e2e.yml`: scripthammer, e2e-tests, e2e-ui |
| TortoiseWolfe/geolarp | 0 of 17 | `docker-compose.yml`: geolarp, builder, supabase-db, supabase-kong, supabase-auth, supabase-rest, supabase-realtime, supabase-storage, supabase-edge-runtime, supabase-meta, supabase-studio, supabase-mail, speckit, dotnet-messaging<br>`docker/docker-compose.e2e.yml`: geolarp, e2e-tests, e2e-ui |
| TortoiseWolfe/grand-daze | 0 of 17 | `docker-compose.yml`: grand-daze, builder, supabase-db, supabase-kong, supabase-auth, supabase-rest, supabase-realtime, supabase-storage, supabase-edge-runtime, supabase-meta, supabase-studio, supabase-mail, speckit, dotnet-messaging<br>`docker/docker-compose.e2e.yml`: grand-daze, e2e-tests, e2e-ui |
| TortoiseWolfe/HatCoatAndBoots | 0 of 14 | `docker-compose.yml`: scripthammer, supabase-db, supabase-kong, supabase-auth, supabase-rest, supabase-realtime, supabase-storage, supabase-meta, supabase-studio, supabase-mail, speckit<br>`docker/docker-compose.e2e.yml`: scripthammer, e2e-tests, e2e-ui |
| TortoiseWolfe/RescueDogs | 0 of 14 | `docker-compose.yml`: rescuedogs, supabase-db, supabase-kong, supabase-auth, supabase-rest, supabase-realtime, supabase-storage, supabase-meta, supabase-studio, supabase-mail, speckit<br>`docker/docker-compose.e2e.yml`: rescuedogs, e2e-tests, e2e-ui |
| TortoiseWolfe/SpokeToWork | 0 of 14 | `docker-compose.yml`: spoketowork, builder, supabase-db, supabase-init, supabase-auth, supabase-rest, supabase-meta, supabase-realtime, supabase-kong, supabase-studio<br>`docker/docker-compose.e2e-storage.yml`: supabase-storage<br>`docker/docker-compose.e2e.yml`: spoketowork, e2e-tests, e2e-ui |
| TortoiseWolfe/eightysix | 0 of 14 | `docker-compose.yml`: eightysix, supabase-db, supabase-kong, supabase-auth, supabase-rest, supabase-realtime, supabase-storage, supabase-meta, supabase-studio, supabase-mail, speckit<br>`docker/docker-compose.e2e.yml`: eightysix, e2e-tests, e2e-ui |
| TortoiseWolfe/KDG-testing-interview | 0 of 7 | `compose.yaml`: db, api, api-tests, client, client-tests, k6, e2e-tests |
| TortoiseWolfe/RedWood-Blog | 0 of 7 | `docker-compose.dev.yml`: redwood, db, console<br>`docker-compose.prod.yml`: api, web, db, console |
| TortoiseWolfe/gig-city-drupal | 0 of 5 | `compose.yaml`: mariadb, php, nginx, crond, mailpit |
| TortoiseWolfe/GrimGlow_planning | 0 of 4 | `comic/wireframes/docker-compose.yml`: viewer<br>`docker-compose.yml`: comfyui, kohya-trainer, wireframe-viewer |
| TortoiseWolfe/HogBall | 0 of 4 | `docker-compose.yml`: hogball<br>`docker/docker-compose.e2e.yml`: hogball, e2e-tests, e2e-ui |
| TortoiseWolfe/geolarp_archived | 0 of 3 | `docker-compose.yml`: app, postgres, redis |
| TortoiseWolfe/openclaw | 0 of 3 | `deploy/lightpanda/compose.yaml`: lightpanda<br>`docker-compose.yml`: openclaw-gateway, openclaw-cli |
| TurtleWolfe/DockerStoryBook | 0 of 3 | `docker-compose.yml`: client<br>`react_docker/docker-compose.yml`: client, story |
| TortoiseWolfe/OBS_MCP_bot | 2 of 4 | `docker-compose.prod.yml`: speckit<br>`docker-compose.yml`: speckit |
| TortoiseWolfe/ScriptHammer_v001 | 0 of 2 | `compose.yaml`: speckit, scripthammer |
| TortoiseWolfe/react_scaffolding | 0 of 2 | `docker-compose.debug.yml`: react_scaffolding<br>`docker-compose.yml`: react_scaffolding |
| TortoiseWolfe/runit | 0 of 2 | `compose.yaml`: checks, shell |
| TortoiseWolfe/stack | 34 of 36 | `stacks/track/docker-compose.yml`: track, agent |
| TurtleWolfe/DockerReact | 0 of 2 | `docker-compose.yml`: client<br>`react_docker/docker-compose.yml`: story |
| TurtleWolfe/react_scaffolding | 0 of 2 | `docker-compose.debug.yml`: react_scaffolding<br>`docker-compose.yml`: react_scaffolding |
| TortoiseWolfe/First-Frame | 0 of 1 | `docker-compose.yml`: speckit |
| TortoiseWolfe/First_Frame | 0 of 1 | `docker-compose.yml`: speckit |
| TortoiseWolfe/PeerMentor | 0 of 1 | `docker-compose.yml`: speckit |
| TortoiseWolfe/Resume | 0 of 1 | `docker-compose.yml`: app |
| TortoiseWolfe/SpokeToWork-MVP | 0 of 1 | `docker-compose.yml`: speckit |
| TortoiseWolfe/The_House_that_Code_Built | 0 of 1 | `House_Code/docker-compose.yml`: web |
| TortoiseWolfe/hello-world-ai | 0 of 1 | `docker-compose.yml`: hello-world-ai |
| TortoiseWolfe/nextjs-tutorial | 0 of 1 | `next-app/compose.yaml`: app |
| TortoiseWolfe/Claude_Commandz | 1 of 1 | none |
| TortoiseWolfe/chat-table | 2 of 2 | none |
