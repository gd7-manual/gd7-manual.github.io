---
title: PDM
nav_order: 10
has_children: true
---

# PDM

The dash can show channel states and currents from a power distribution module over CAN. Supported devices include Haltech PD16, Link Razor, MoTeC, ECUMaster and dingoPDM, plus a [generic protocol](/pdm/generic.html).

More to be added & tested!

| Protocol | Tested? |
| -- | -- |
| [Generic / dingoPDM](/pdm/generic.html) | ✓ |
| Haltech PD16 | ✗ |
| Link Razor | ✗ |
| MoTeC | ✗ |
| ECUMaster | ✗ |

## Setup

Up to 4 PDM's can be enabled, with a total of **32 channels.**

<div class="img-side">
<a href="/assets/images/menu_pdm.png" target="_blank"><img src="/assets/images/menu_pdm.png" alt="PDM Menu"></a>
<div markdown="1">
Set a name, base CAN ID, number of channels, and protocol for each PDM.

</div>
</div>

<div class="img-side">
<a href="/assets/images/menu_pdm_channel.png" target="_blank"><img src="/assets/images/menu_pdm_channel.png" alt="PDM Channels"></a>
<div markdown="1">
Set a name and current limit (display only) for each channel.

</div>
</div>

### Display

<div class="img-side">
<a href="/assets/images/page_pdm_tiles.png" target="_blank"><img src="/assets/images/page_pdm_tiles.png" alt="PDM Tiles"></a>
<div markdown="1">
Examples of tiles to display PDM information.

</div>
</div>