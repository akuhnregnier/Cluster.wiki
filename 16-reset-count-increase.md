


***
The ext reset counter increases once every 16 resets, because it only *sees* the top 12-bits. Thus, it is shifted left (<< 4) by 4 bits, and since 2**4 = 16, the previous result follows.