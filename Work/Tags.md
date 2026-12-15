# Tag system (proposal, vault-wide)

Rules: lowercase, `-` between words (no `_`), hierarchical with `/`, singular nouns.
Searching a parent tag (`dev`) also finds every child (`dev/lang/zig`).
Nest B under A only if everything tagged B is also A; when a note is also about something else, add a second tag.

## Note type (replaces `note`, which is on 318 files and carries no meaning)
type/note · type/todo · type/journal · type/guide · type/tip · type/idea · type/spec · type/question · type/list

## Work kind (only on Work entries, exactly one)
work/project · work/contribution · work/experience · work/job · work/client · work/media · work/teaching · work/idea

## Topics
dev
  dev/lang/{csharp, cpp, c, zig, rust, python, lua, js, ts, sql, shell, glsl, hlsl, dart, pawn, css}
  dev/tool        CLI and desktop utilities
  dev/lib         libraries and bindings
  dev/web
  dev/database
  dev/editor/neovim
  dev/ai          LLM-related work
  dev/gamedev     game development (mostly code; add media/* tags for art or audio)
    dev/gamedev/{unity, engine, jam, tool, physics, shader, design}
devops
  devops/container (podman, docker) · devops/homelab · devops/monitoring · devops/network
  devops/security · devops/backup · devops/git · devops/storage (zfs)
linux
  linux/distro · linux/hyprland · linux/wayland · linux/ricing · linux/audio (pipewire) · linux/nvidia
media
  media/video · media/video/edit · media/3d · media/2d · media/audio · media/music · media/design · media/theme
game (playing, mods, configs)
  game/cs/{cs16, css, csgo, cs2} · game/gd · game/lethal-company · game/minecraft …
open-source · docs · i18n · university/metropolitan · teaching · freelance
Non-tech (kept as they are, only normalized): religion/orthodoxy, religion/bible (was `bible`),
food/recipe, plant, health/medicinal/*, trip, homesteading …

## Merges
note→type/note · todo→type/todo · tip→type/tip · guide→type/guide · journal→type/journal
dev/programming→dev · code→dev · csharp→dev/lang/csharp · dev/cpp→dev/lang/cpp · python→dev/lang/python
zig→dev/lang/zig · unity→dev/gamedev/unity · 3d/blender→media/3d · 2d→media/2d · audio→media/audio
container/podman/docker→devops/container · dev/server/dev/hosting→devops/homelab · git→devops/git
nvim→dev/editor/neovim · gd→game/gd · lethal_company→game/lethal-company · 3d_print→making/3d-print
christianity→religion/christianity · metropolitan/university→university/metropolitan
