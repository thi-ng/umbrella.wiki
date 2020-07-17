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