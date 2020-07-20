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
aval: "=\""! .(?+'"'!) => join ;
vattrib: <WS1> <sym> <aval> ;
battrib: <WS1> <sym>(?-<WS1>) => hoist ;
attrib: (<vattrib> | <battrib>) ;
elstart: '<'! <sym> <attrib>* '>'! ;
elend: "</"! <sym> '>'! => discard ;
voidtag: '<'! <sym> <attrib>* <WS0> "/>"! ;
body: .(?-'<'!) => join ;
elem: <elstart> (<body> | <elem> | <voidtag>)* <elend> ;
main: (<elem> | <voidtag> | <WS1>)* ;
```

[Playground](https://demo.thi.ng/umbrella/parse-playground/#ldoBmXN5bTogW0EtWmEtejAtOTpcLV8uXSsgPT4gam9pbiA7CmF2YWw6ICI9XCIiISAuKD8rJyInISkgPT4gam9pbiA7CnZhdHRyaWI6IDxXUzE-IDxzeW0-IDxhdmFsPiA7CmJhdHRyaWI6IDxXUzE-IDxzeW0-KD8tPFdTMT4pID0-IGhvaXN0IDsKYXR0cmliOiAoPHZhdHRyaWI-IHwgPGJhdHRyaWI-KSA7CmVsc3RhcnQ6ICc8JyEgPHN5bT4gPGF0dHJpYj4qICc-JyEgOwplbGVuZDogIjwvIiEgPHN5bT4gJz4nISA9PiBkaXNjYXJkIDsKdm9pZHRhZzogJzwnISA8c3ltPiA8YXR0cmliPiogPFdTMD4gIi8-IiEgOwpib2R5OiAuKD8tJzwnISkgPT4gam9pbiA7CmVsZW06IDxlbHN0YXJ0PiAoPGJvZHk-IHwgPGVsZW0-IHwgPHZvaWR0YWc-KSogPGVsZW5kPiA7Cm1haW46ICg8ZWxlbT4gfCA8dm9pZHRhZz4gfCA8V1MxPikqIDukbWFpbtl2PG1haW4gZGlzYWJsZWQgaWQ9ImZvbyIgY2xhc3M9ImJsYWNrIHdoaXRlIj4KICA8cD5mb288L3A-CiAgaGVsbG8KICA8cD5iYXI8L3A-CiAgdGhlcmUKICA8aW1nIHNyYz0iYWJjLnBuZyIvPgo8L21haW4-CqCg)

## Markdown(ish)

```
DNL1: <DNL>+ => discard ;
DNL2: <NL>{2,} ;
inlinedelim: ( "![" | '[' | "**" | "_" | "~~" | '`' ) ;
delim: ( <inlinedelim> | <DNL2> ) ;
delim1: ( <inlinedelim> | <NL> ) ;
body: .(?-<delim>!) => join ;
body1: .(?-<delim1>!) => join ;

ref: "[["! .(?+"]]"!) => join ;
label: .(?+']'!) => join ;
target: .(?+')'!) => join ;
link: '['! <label> '('! <target> ;
img: "!["! <label> '('! <target> ;
bold: "**"! .(?+"**"!) => join ;
italic: "_"! .(?+"_"!) => join ;
code: '`'! .(?+'`'!) => join ;
strike: "~~"! .(?+"~~"!) => join ;
para: (<ref> | <img> | <link> | <bold> | <italic> | <strike> | <code> | <body>)* <DNL2>! ;

hdlevel: '#'+ => count ;
hd: <LSTART> <hdlevel> <WS0>
    (<ref> | <img> | <link> | <bold> | <italic> | <strike> | <code> | <body1> )* <DNL1> ;

lilevel: ' '* => count ;
ulid: <DNL> <WS0> '-'! ;
ulidelim: ( <delim> | <ulid> ) ;
ulibody: .(?-<ulidelim>!) => join ;
todo: '['! [ xX] ']'! <WS1> => hoistR ;
ulitem: <LSTART> <lilevel> "- "! <todo>?
        (<ref> | <img> | <link> | <bold> | <italic> | <strike> | <code> | <ulibody> )* <DNL> ;
ulist: <ulitem>+ <DNL1> ;

uint: <DIGIT>+ => join ;
olid: <DNL> <WS0> <DIGIT>+! '.'! ;
olidelim: ( <delim> | <olid> ) ;
olibody: .(?-<olidelim>!) => join ;
olitem: <LSTART> <lilevel> <uint> ". "! <todo>?
        (<ref> | <img> | <link> | <bold> | <italic> | <strike> | <code> | <olibody> )* <DNL> ;
olist: <olitem>+ <DNL1> ;

codeblock: <LSTART> "```"! <codemeta> <codebody> <DNL1> ;
codemeta: .(?+<NL>!) => join ;
codebody: .(?+"```"!) => join ;

bqline: <LSTART> "> "!
        (<ref> | <img> | <link> | <bold> | <italic> | <strike> | <code> | <body1>)* <DNL> ;
bquote: <bqline>+ <DNL1> ;

tdelim: (<inlinedelim> | '|' ) ;
tbody: .(?-<tdelim>!) => join ;
tcell: <WS0> (<ref> | <img> | <link> | <bold> | <italic> | <strike> | <code> | <tbody> )* '|'! ;
trow: <LSTART> '|'! <tcell>(?+<DNL>) ;
table: <trow>+ <DNL1> ;

hr: "--"! '-'!(?-<NL>!) <DNL1> ;

main: <WS0> (<hd> | <ulist> | <olist> | <bquote> | <codeblock> | <table> | <hr> | <para>)* ;
```

[Playground](https://demo.thi.ng/umbrella/parse-playground/#ldoHzkROTDE6IDxETkw-KyA9PiBkaXNjYXJkIDsKRE5MMjogPE5MPnsyLH0gOwppbmxpbmVkZWxpbTogKCAiIVsiIHwgJ1snIHwgIioqIiB8ICJfIiB8ICJ-fiIgfCAnYCcgKSA7CmRlbGltOiAoIDxpbmxpbmVkZWxpbT4gfCA8RE5MMj4gKSA7CmRlbGltMTogKCA8aW5saW5lZGVsaW0-IHwgPE5MPiApIDsKYm9keTogLig_LTxkZWxpbT4hKSA9PiBqb2luIDsKYm9keTE6IC4oPy08ZGVsaW0xPiEpID0-IGpvaW4gOwoKcmVmOiAiW1siISAuKD8rIl1dIiEpID0-IGpvaW4gOwpsYWJlbDogLig_KyddJyEpID0-IGpvaW4gOwp0YXJnZXQ6IC4oPysnKSchKSA9PiBqb2luIDsKbGluazogJ1snISA8bGFiZWw-ICcoJyEgPHRhcmdldD4gOwppbWc6ICIhWyIhIDxsYWJlbD4gJygnISA8dGFyZ2V0PiA7CmJvbGQ6ICIqKiIhIC4oPysiKioiISkgPT4gam9pbiA7Cml0YWxpYzogIl8iISAuKD8rIl8iISkgPT4gam9pbiA7CmNvZGU6ICdgJyEgLig_KydgJyEpID0-IGpvaW4gOwpzdHJpa2U6ICJ-fiIhIC4oPysifn4iISkgPT4gam9pbiA7CnBhcmE6ICg8cmVmPiB8IDxpbWc-IHwgPGxpbms-IHwgPGJvbGQ-IHwgPGl0YWxpYz4gfCA8c3RyaWtlPiB8IDxjb2RlPiB8IDxib2R5PikqIDxETkwyPiEgOwoKaGRsZXZlbDogJyMnKyA9PiBjb3VudCA7CmhkOiA8TFNUQVJUPiA8aGRsZXZlbD4gPFdTMD4KICAgICg8cmVmPiB8IDxpbWc-IHwgPGxpbms-IHwgPGJvbGQ-IHwgPGl0YWxpYz4gfCA8c3RyaWtlPiB8IDxjb2RlPiB8IDxib2R5MT4gKSogPEROTDE-IDsKCmxpbGV2ZWw6ICcgJyogPT4gY291bnQgOwp1bGlkOiA8RE5MPiA8V1MwPiAnLSchIDsKdWxpZGVsaW06ICggPGRlbGltPiB8IDx1bGlkPiApIDsKdWxpYm9keTogLig_LTx1bGlkZWxpbT4hKSA9PiBqb2luIDsKdG9kbzogJ1snISBbIHhYXSAnXSchIDxXUzE-ID0-IGhvaXN0UiA7CnVsaXRlbTogPExTVEFSVD4gPGxpbGV2ZWw-ICItICIhIDx0b2RvPj8KICAgICAgICAoPHJlZj4gfCA8aW1nPiB8IDxsaW5rPiB8IDxib2xkPiB8IDxpdGFsaWM-IHwgPHN0cmlrZT4gfCA8Y29kZT4gfCA8dWxpYm9keT4gKSogPEROTD4gOwp1bGlzdDogPHVsaXRlbT4rIDxETkwxPiA7Cgp1aW50OiA8RElHSVQ-KyA9PiBqb2luIDsKb2xpZDogPEROTD4gPFdTMD4gPERJR0lUPishICcuJyEgOwpvbGlkZWxpbTogKCA8ZGVsaW0-IHwgPG9saWQ-ICkgOwpvbGlib2R5OiAuKD8tPG9saWRlbGltPiEpID0-IGpvaW4gOwpvbGl0ZW06IDxMU1RBUlQ-IDxsaWxldmVsPiA8dWludD4gIi4gIiEgPHRvZG8-PwogICAgICAgICg8cmVmPiB8IDxpbWc-IHwgPGxpbms-IHwgPGJvbGQ-IHwgPGl0YWxpYz4gfCA8c3RyaWtlPiB8IDxjb2RlPiB8IDxvbGlib2R5PiApKiA8RE5MPiA7Cm9saXN0OiA8b2xpdGVtPisgPEROTDE-IDsKCmNvZGVibG9jazogPExTVEFSVD4gImBgYCIhIDxjb2RlbWV0YT4gPGNvZGVib2R5PiA8RE5MMT4gOwpjb2RlbWV0YTogLig_KzxOTD4hKSA9PiBqb2luIDsKY29kZWJvZHk6IC4oPysiYGBgIiEpID0-IGpvaW4gOwoKYnFsaW5lOiA8TFNUQVJUPiAiPiAiIQogICAgICAgICg8cmVmPiB8IDxpbWc-IHwgPGxpbms-IHwgPGJvbGQ-IHwgPGl0YWxpYz4gfCA8c3RyaWtlPiB8IDxjb2RlPiB8IDxib2R5MT4pKiA8RE5MPiA7CmJxdW90ZTogPGJxbGluZT4rIDxETkwxPiA7Cgp0ZGVsaW06ICg8aW5saW5lZGVsaW0-IHwgJ3wnICkgOwp0Ym9keTogLig_LTx0ZGVsaW0-ISkgPT4gam9pbiA7CnRjZWxsOiA8V1MwPiAoPHJlZj4gfCA8aW1nPiB8IDxsaW5rPiB8IDxib2xkPiB8IDxpdGFsaWM-IHwgPHN0cmlrZT4gfCA8Y29kZT4gfCA8dGJvZHk-ICkqICd8JyEgOwp0cm93OiA8TFNUQVJUPiAnfCchIDx0Y2VsbD4oPys8RE5MPikgOwp0YWJsZTogPHRyb3c-KyA8RE5MMT4gOwoKaHI6ICItLSIhICctJyEoPy08Tkw-ISkgPEROTDE-IDsKCm1haW46IDxXUzA-ICg8aGQ-IHwgPHVsaXN0PiB8IDxvbGlzdD4gfCA8YnF1b3RlPiB8IDxjb2RlYmxvY2s-IHwgPHRhYmxlPiB8IDxocj4gfCA8cGFyYT4pKiA7CqRtYWlu2gKAPiAiVG8gYmUgb3Igbm90IHRvIGJlLi4uIgo-IC0tIFNoYWtlc3BlYXJlCgpUaGUgW1t0aGkubmcgcHJvamVjdHxwcm9qZWN0OnRoaS5uZ11dIGhhcyBiZWVuIGluICoqb25nb2luZyBkZXZlbG9wbWVudCoqIHNpbmNlCltbdGFnOjIwMTJdXSwgfn5pbml0aWFsbHl-fiBgb25seWAgZm9jdXNlZCBvbiAhW0Nsb2p1cmVdKGNsai1sb2dvLnBuZykuLi4KCgoxLiBibG9vZAogIDIuICoqc3dlYXQqKiBhbmQKICAgIDMuIGBjb2RlYAoyLiBsYXN0IFtpdGVtXSh1cmwpIHdpdGggX2xpbmtfCgotLS0tLS0tLQoKYGBgdHMgbGluZW51bQovLyB0cnVseSByZW1hcmthYmxlCmNvbnN0IGZvbyA9IDQyOwpgYGAKCiMjIFdoYXRldmVyIF90aGlzXyBgaXNgLi4uICFbZm9vXShkc2hkamRrKQoKLSBhbmQgW3NvXShibGFoKSAqKml0KiogW1tnb2VzIGZyb20gaGVyZV1dOgogICAgLSBuZXN0ZWQgaXRlbQogICAgICB3aXRoIGxpbmUgYnJlYWsKLSBiYWNrIHRvIHRvcC1sZXZlbAoKfCBpZCAgIHwgZm9vICAgICAgICB8ICoqYmFyKiogfAp8LS0tLS0tfC0tLS0tLS0tLS0tLXwtLS0tLS0tLS18CnwgYDIzYCB8IH5-aWdub3Jlfn4gfCBfaXRfLiAgIHwKCiMjIyBUb2RvIGxpc3QKCi0gWyBdIHRvZG8gYWJjCiAgICAtIFt4XSBkb25lIGRlZgoKLS0tCqCg)