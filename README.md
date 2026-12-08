# harmnqeeg-cbrain

CBRAIN plugin package for [HarMNqEEG](https://github.com/Andesha/HarMNqEEG). It holds
the Boutiques descriptor that tells [CBRAIN](https://github.com/aces/cbrain) how to run
the tool's container.

| | |
| --- | --- |
| Descriptor | [`boutiques_descriptors/HarMNqEEG.json`](boutiques_descriptors/HarMNqEEG.json) |
| Tool version | `1.1.0` |
| Container | [`tk11br/harmnqeeg:1.1.0`](https://hub.docker.com/r/tk11br/harmnqeeg), run by CBRAIN through Singularity |
| Source and build | [Andesha/HarMNqEEG](https://github.com/Andesha/HarMNqEEG), see `rebuild/` |
| Maintainer | Tyler Collins ([Andesha](https://github.com/Andesha)) |

## Install on a CBRAIN instance

Same steps as any CBRAIN plugin package
([aces/cbrain-plugins-neuro](https://github.com/aces/cbrain-plugins-neuro#how-to-install-this-package)
has the full version).

```bash
cd /path/to/BrainPortal/cbrain_plugins
git clone git@github.com:Andesha/harmnqeeg-cbrain.git
rake cbrain:plugins:install:all        # BrainPortal side
rake cbrain:plugins:install:plugins    # each separate Bourreau
```

Then restart the BrainPortal and Bourreau servers.

## Validate

```bash
uvx --from boutiques bosh validate boutiques_descriptors/HarMNqEEG.json
```

## Release a new version

1. Build, verify and push the image from
   [Andesha/HarMNqEEG](https://github.com/Andesha/HarMNqEEG) (see `rebuild/README.md`).
2. Set `tool-version` and `container-image.image` in the descriptor to the new tag.
3. Validate, commit, and ask the CBRAIN admins to pull the update.

## History

Version `1.0.0` was built by Eng. Tania Perez Ramirez (Cuban Center for Neurosciences).
Its descriptor and image (`tperezdevelopment90/harmnqeeg:1.0.0`) were published from
her accounts. This repo carries the descriptor forward from `1.1.0`, with her credited
as the original CBRAIN tool author.
