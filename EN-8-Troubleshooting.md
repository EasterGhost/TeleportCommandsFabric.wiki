# 8 Troubleshooting

<p><strong><a href="8-Troubleshooting">中文版本</a></strong> <span style="opacity:.55">|</span> <span style="opacity:.65">English version</span></p>

## Command Unavailable

First check if the module is disabled. Use `/tpc enable <module>` if needed. `/teleportcommands` still works as a compatibility alias. Then verify sender permission and command spelling (for example `worldspawn` vs `rtp`).

## Config Changes Not Taking Effect

If config file was edited manually, run `/tpc reload`.  
If values were changed via admin commands, they are usually saved immediately and no extra reload is needed. Also confirm JSON itself is valid.

## `/back` Fails

`/back` only tracks latest death location, and records are cleared after server restart. Also, if target is unsafe and safety check is not bypassed, teleport can fail.

## `/rtp` Fails

Usually check whether `rtp.radius` is too small or not suitable. In some terrains/restricted regions, finding safe points may consistently fail.

## Xaero Waypoints Not Updating

Confirm `xaero.enabled=true` and that client has Xaero installed. If `syncIntervalSeconds` is large, updates may appear delayed. If config was edited manually, run `/tpc reload` first.

