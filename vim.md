## motions/moving
### within a line

mapping | desc
---|---
`h`,`l` | move left/right by character
`w`     | forward one (**w**)ord
`b` 	| move (**b**)ackward one word
`e`	| move forward to the (**e**)nd a word
`f<char>`,`F<char>`  | (**f**)ind a character forward/backward in a line and move to it
`t<char>`,`T<char>` | find a character forward/backward in a line and move un(**t**)il it
`;` 	| repeat last f, t, F, or T command
`,` 	| repeat last f, t, F, or T command in opposite direction

### within a file

mapping | desc
---|---
`j`, `k` | move up/down one line
`H`,`M`,`L` | move (**H**)igh, (**M**)iddle, or (**L**)ow within the viewport
`zt`,`zz`,`zb` | change viewport so that current line **t**opmost, in **z**e middle, **b**ottommost
`/`     | search
`n`, `N` | repeat last search down/up the file
`N`	| repeat last search in opposite direction
`C-u`, `C-d` |	move (**u**)p or (**d**)own (half a viewport)
`<NN>G`,`:<NN>` | (**G**)o to line number `<NN>`
`gg` | move to the top of the file
`G` | move to the bottom of the file