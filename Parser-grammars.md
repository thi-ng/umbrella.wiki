## S-expression grammar

Lisp / Clojure / WASM-style languages & data structures

```text
list: '('! <expr> ')'! ;
vec: '['! <expr> ']'! ;
sym: ( <ALPHA_NUM> | [?!$+\u002d*/.~#^=<>] )+ => join ;
expr: ( <FLOAT> | <STRING> | <sym> | <list> | <vec> | <WS1> )* ;
main: <START> <expr> <END> => hoist ;
```

[Playground](https://demo.thi.ng/umbrella/parse-playground/#ldnQbGlzdDogJygnISA8ZXhwcj4gJyknISA7CnZlYzogJ1snISA8ZXhwcj4gJ10nISA7CnN5bTogKCA8QUxQSEFfTlVNPiB8IFs_ISQrXHUwMDJkKi8ufiNePTw-XSApKyA9PiBqb2luIDsKZXhwcjogKCA8RkxPQVQ-IHwgPFNUUklORz4gfCA8c3ltPiB8IDxsaXN0PiB8IDx2ZWM-IHwgPFdTMT4gKSogOwptYWluOiA8U1RBUlQ-IDxleHByPiA8RU5EPiA9PiBob2lzdCA7CqRtYWlu2UgoZGVmIGhlbGxvICh4KSAoc3RyICJoZWxsbywgIiB4KSkKKHByaW50IChoZWxsbyAtMTIuMykpCgpbMSAyICIzIiAoNCA1KV2goA)

## Forth style language grammar

```text
# forth style grammar w/ additional line & stack comments, quotations
csym: [a-z0-9]+ => join ;
sym: [a-z0-9+\-*/$#!]+ => join ;
comment: '#'! <WS0> .(?-<LEND>) => join ;
sfxpart: ( <csym> | <WS1>)+ ;
stackfx: <WS1> '('! <sfxpart> "--"! <sfxpart>? ')'! ;
prim: (<FLOAT> | <STRING>) ;
quote: '['! ( <comment> | <prim> | <sym> | <quote> | <WS1> )* ']'! ;
def: ':'! <WS1> <sym> <stackfx>? <WS1> ( <comment> | <prim> | <sym> | <quote> | <WS1> )+ ';'! ;
main: ( <comment> | <prim> | <sym> | <def> | <quote> | <WS1> )+ ;
```

[Playground](https://demo.thi.ng/umbrella/parse-playground/#ldoCAiMgZm9ydGggc3R5bGUgZ3JhbW1hciB3LyBhZGRpdGlvbmFsIGxpbmUgJiBzdGFjayBjb21tZW50cywgcXVvdGF0aW9ucwpjc3ltOiBbYS16MC05XSsgPT4gam9pbiA7CnN5bTogW2EtejAtOStcLSovJCMhXSsgPT4gam9pbiA7CmNvbW1lbnQ6ICcjJyEgPFdTMD4gLig_LTxMRU5EPikgPT4gam9pbiA7CnNmeHBhcnQ6ICggPGNzeW0-IHwgPFdTMT4pKyA7CnN0YWNrZng6IDxXUzE-ICcoJyEgPHNmeHBhcnQ-ICItLSIhIDxzZnhwYXJ0Pj8gJyknISA7CnByaW06ICg8RkxPQVQ-IHwgPFNUUklORz4pIDsKcXVvdGU6ICdbJyEgKCA8Y29tbWVudD4gfCA8cHJpbT4gfCA8c3ltPiB8IDxxdW90ZT4gfCA8V1MxPiApKiAnXSchIDsKZGVmOiAnOichIDxXUzE-IDxzeW0-IDxzdGFja2Z4Pj8gPFdTMT4gKCA8Y29tbWVudD4gfCA8cHJpbT4gfCA8c3ltPiB8IDxxdW90ZT4gfCA8V1MxPiApKyAnOychIDsKbWFpbjogKCA8Y29tbWVudD4gfCA8cHJpbT4gfCA8c3ltPiB8IDxkZWY-IHwgPHF1b3RlPiB8IDxXUzE-ICkrIDukbWFpbtlIIyBmb28KOiBtYWRkICggYSBiIGMgLS0gbiApIC1yb3QgKiArIDsKOiBub2Z4IFtmb28gW2Jhcl1dIDsKCjMgNSAxMCBtYWRk2Sk6IG1hZGQgKCBhYmJhIGIgYyAtLSBhIGIgYyApIC1yb3QgKiArIDsKCr1bLTEuMjMgWzIgYWJjIFtdXSAiaGkiXSAiZm9vIg)

## XML(ish)

```text
sym: [A-Za-z0-9:\-_.]+ => join ;
aval: .(?+'"'!) => join ;
vattrib: <WS1> <sym> "=\""! <aval> ;
battrib: <WS1> <sym>(?-<WS1>) => hoist ;
attrib: (<vattrib> | <battrib>) ;
elstart: '<'! <sym> <attrib>* '>'! ;
elend: "</"! <sym> '>'! => discard ;
voidtag: '<'! <sym> <attrib>* <WS0> "/>"! ;
body: .(?-'<'!) => join ;
elem: <elstart> (<body> | <elem> | <voidtag>)* <elend> ;
main: (<elem> | <voidtag> | <WS1>)* ;
```

[Playground](https://demo.thi.ng/umbrella/parse-playground/#ldoBmXN5bTogW0EtWmEtejAtOTpcLV8uXSsgPT4gam9pbiA7CmF2YWw6IC4oPysnIichKSA9PiBqb2luIDsKdmF0dHJpYjogPFdTMT4gPHN5bT4gIj1cIiIhIDxhdmFsPiA7CmJhdHRyaWI6IDxXUzE-IDxzeW0-KD8tPFdTMT4pID0-IGhvaXN0IDsKYXR0cmliOiAoPHZhdHRyaWI-IHwgPGJhdHRyaWI-KSA7CmVsc3RhcnQ6ICc8JyEgPHN5bT4gPGF0dHJpYj4qICc-JyEgOwplbGVuZDogIjwvIiEgPHN5bT4gJz4nISA9PiBkaXNjYXJkIDsKdm9pZHRhZzogJzwnISA8c3ltPiA8YXR0cmliPiogPFdTMD4gIi8-IiEgOwpib2R5OiAuKD8tJzwnISkgPT4gam9pbiA7CmVsZW06IDxlbHN0YXJ0PiAoPGJvZHk-IHwgPGVsZW0-IHwgPHZvaWR0YWc-KSogPGVsZW5kPiA7Cm1haW46ICg8ZWxlbT4gfCA8dm9pZHRhZz4gfCA8V1MxPikqIDukbWFpbtl2PG1haW4gZGlzYWJsZWQgaWQ9ImZvbyIgY2xhc3M9ImJsYWNrIHdoaXRlIj4KICA8cD5mb288L3A-CiAgaGVsbG8KICA8cD5iYXI8L3A-CiAgdGhlcmUKICA8aW1nIHNyYz0iYWJjLnBuZyIvPgo8L21haW4-CqCg)