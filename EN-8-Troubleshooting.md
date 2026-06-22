# 8 Troubleshooting

<p><strong><a href="8-Troubleshooting">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

## Command Unavailable

First check if the module is disabled. Use `/tpc enable <module>` if needed. Then verify sender permission and command spelling (for example `worldspawn` vs `rtp`).

## Config Changes Not Taking Effect

If config file was edited manually, run `/tpc reload`.  
If values were changed via admin commands, they are usually saved immediately and no extra reload is needed. Also confirm JSON itself is valid.

## Need More Logs

When troubleshooting intermittent issues, temporarily run `/tpc debug true` to enable extra diagnostic logs. After reproducing the issue and collecting logs, run `/tpc debug false` to avoid long-term diagnostic noise.

## `/back` Fails

`/back` defaults to the latest death location, and that record is cleared after server restart. Also, if target is unsafe and safety check is not bypassed, teleport can fail. If you recently used `home`, `warp`, `worldspawn`, or `rtp`, try `/back tp` as well.

## `/rtp` Fails

Usually check whether `rtp.maxRadius` and `rtp.minRadius` are set appropriately or not suitable. In some terrains/restricted regions, finding safe points may consistently fail.

## Map Waypoints Not Updating

Confirm the `integration` module is enabled (the config file field is `xaero.enabled=true`) and that the client has this mod plus a supported map mod installed. If `syncIntervalSeconds` is large, updates may appear delayed. If config was edited manually, run `/tpc reload` first.

If only specific homes or warps are missing, the issue may be visibility state rather than sync itself: check `/maphome`, `/mapwarp`, and `/gwarpmap`.
