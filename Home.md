## Transformation Examples

### Dashes

#### Replace two dashes with an en dash
`--` → `–`

#### Replace three dashes with an em dash
`---` → `—`

#### Replace spaced dash with an em dash, `replaceSpacedDashesWithEmDash` (disabled by default)
`Please call my lawyer - Richard Smith` → `Please call my lawyer—Richard Smith`


***


### Ellipsis

#### Replace multiple periods with a single ellipsis
`Sentence ... another sentence` → `Sentence … another sentence` (3 or more periods)  
`Sentence ending...` → `Sentence ending…` (3 or more periods)

#### Replace two periods between words (spaces) with an ellipsis
`Sentence .. another sentence` → `Sentence … another sentence`

#### Replace multiple periods/ellipsis combinations with a single ellipsis   
`Sentence ending….....` → `Sentence ending…`  
`Sentence ending….…` → `Sentence ending…`  
`Sentence ending.….....` → `Sentence ending…`  

#### Fix spacing when ellipsis is used around commas
`We sell apples, oranges, …, bananas.` → `We sell apples, oranges, …, bananas.`  
`We sell apples, oranges,…, bananas.` → `We sell apples, oranges, …, bananas.`  
`We sell apples, oranges,… , bananas.` → `We sell apples, oranges, …, bananas.`  
`We sell apples, oranges, … , bananas.` → `We sell apples, oranges, …, bananas.`  


***


### Single Quotes

#### ’n’ contractions
`Fish 'n' Chips` → `Fish ’n’ Chips`

#### Contracted word beginnings
> `cause`, `em`, `mid`, `midst`, `mongst`, `prentice`, `round`, `sblood`, `ssdeath`, `sfoot`, `sheart`, `shun`, `slid`, `slife`, `slight`, `snails`, `strewth`, `til`, `tis`, `twas`, `tween`, `twere`, `twill`, `twixt`, `twould`

`'cause` → `’cause`  
`'til` → `’til`

#### Contractions/apostrophes

`I'm` → `I’m`  
`Hers'` → `Hers’`  
`Expo '70` → `Expo ’70`  
`69'ers` → `69’ers`  
`iPhone6's` → `iPhone6’s`  
`1990's` → `1990’s`  
`don't` → `don’t`  

#### Single Quote Pairs
Single-quoted expressions are found by looking for `'` pairs with the shortest distance between them. The replacement first selects an open quote, any intervening text and finally a close quote.

`'` → `‘` or `’` depending on context

*** 


### Double Quotes

`"` → `“` or `”` depending on context