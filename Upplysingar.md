IP tolur

10.10.0.0/16 255.255.0.0

16x/16=1x/12

16x/20=1x/16
1x/16=16x/20

2x/25=1x/24
4x/25=1x/23
8x/25=1x/22
16x/25=1x/21

#### V main? 
g0/1 

#### SV internal

#### SV edge
#### HF edge
#### HT edge

/26
skolastofur /25
skrifstofur /24

`10.10.1.0 skr1|SV stofa PC`
`10.10.2.0 skr2|V Stofa PC`
`10.10.3.0 skr3|HF stofa PC`
`10.10.4.0 skr4|HT stofa PC`

`10.10.5.0 sko1|V PC 111`
`10.10.5.128 sko2|V PC 112`
`10.10.6.0 sko3|V PC 121`
`10.10.6.128 sko4|V PC 122`
`10.10.7.0 sko5|V PC 211`
`10.10.7.128 sko6|V PC 212`
`10.10.8.0 sko7|V PC 221`
`10.10.8.128 sko8|V PC 222`
`10.10.9.0 sko9|V PC 311`
`10.10.9.128 sko10|V PC 312`
`10.10.10.0 sko11|V PC 321 `
`10.10.10.128 sko12|V PC 322`

`10.10.11.0 sko13|HF 11`
`10.10.11.128 sko14|HF 12`
`10.10.12.0 sko15|HF 21`
`10.10.12.128 sko16|HF 22`
`10.10.13.0 sko17|HF 31`
`10.10.13.128 sko18|HF 32`

`10.10.14.0 sko19|HT 11`
`10.10.14.128 sko20|HT 12`
`10.10.15.0 sko21|HT 13`
`10.10.15.128 sko22|HT 14`
`10.10.16.0 sko23|HT 15`
`10.10.16.128 sko24|HT 16`

router IP
10.10.100.0/30 Vmain - SV Int  .1 og .2  255.255.255.252
10.10.100.4/30 SV int - SV Edge  .5 og 6
10.10.100.8/30 SV edge - HF edge I .9 og .10
10.10.100.12/30 SV edge - HF edge II .13 og .14
10.10.100.16/30 SV edge - HT edge I .17 og .18
10.10.100.20/30 SV edge - HT edge II .21 og .22
10.10.101.0/24 SV edge - internet .1 og .2

management
/24 -> 4 * /26
10.10.80.0/26
10.10.80.64/26
10.10.80.128/26
10.10.80.192/26
