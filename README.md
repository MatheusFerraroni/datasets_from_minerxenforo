# Brazilian forum conversations

[Miner-XenForo](https://github.com/MatheusFerraroni/miner-xenforo) uses quoted replies to reconstruct conversations within a forum thread. [MCCD](https://github.com/MatheusFerraroni/MCCD) describes the method and links to the paper.

The files live on the Unicamp server. For a first look, choose `conversations_min.zip` in either the [Adrenaline directory](https://www.lrc.ic.unicamp.br/~ferraroni/datasets/adrenaline/) or the [OuterSpace directory](https://www.lrc.ic.unicamp.br/~ferraroni/datasets/outerspace/).

| Contents | Filename | Adrenaline | OuterSpace |
|---|---|---:|---:|
| Sample conversations | `conversations_min.zip` | 31 MB | 29 MB |
| Thread sizes and message lengths | `clear_cache.csv` | 76 MB | 137 MB |
| Reconstructed conversations | `conversations.zip` | 71 GB | 5.4 GB |
| Original threads | `forum.adrenaline.com.br.zip` or `forum.outerspace.com.br.zip` | 2.0 GB | 4.5 GB |

Sizes are approximate figures from the original catalog. Different reply paths can share messages, so take care when splitting conversations into training and evaluation sets. Review forum terms and check for personal information before quoting or redistributing text.
