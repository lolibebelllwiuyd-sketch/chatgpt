# Recovery results

**Status: original source not recovered.**

The input was identified as Luraph v15. Two independent open-source lifters were tried. Both extracted the same 114,175-byte VM chunk but reported zero functions available to lift. The sandbox trace stopped at an endless loop before it could observe the rest of the script.

## Files

- [behavior_trace.luau](behavior_trace.luau) — partial dynamic trace, not the original source. It records only seven statements.
- [recovered.chunk_114175_2004171602.luau](recovered.chunk_114175_2004171602.luau) — extracted Luraph VM chunk; still obfuscated.
- [alternative_recovered.devirt.luau](alternative_recovered.devirt.luau) — empty devirtualizer output header; no functions were lifted.
- [recovered.protos.json](recovered.protos.json) — empty proto map from the first lifter.
- [alternative.log](alternative.log) and [recovery.log](recovery.log) — diagnostic logs.
- [behavior_trace.strings.txt](behavior_trace.strings.txt) — runtime string dump; it includes the large VM payload, not just readable application strings.

Do not treat the VM chunk or behavior trace as a complete, runnable replacement for the original script.
