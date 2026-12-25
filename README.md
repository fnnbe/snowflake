# Snowflake IDs

An illustrated guide to how Snowflake IDs work, and my first project in LaTeX.

**[Read the PDF](https://raw.githubusercontent.com/liquiddevelopmentnet/snowflake/master/Snowflake%20ID.pdf)**
[View the LaTeX source](./Snowflake%20ID.tex)

## Background

I wrote this in 2023, when I was still in middle school. I'd come across
LaTeX and wanted to learn how to use it, especially how to draw diagrams
and explain technical ideas visually.

By then I'd written my own Snowflake ID generators in several languages,
so I had a topic I knew well. The challenge was figuring out how to show
someone else what was going on inside a 64-bit number.

## Inside the write-up

I start with a Discord ID and use color to show where the timestamp ends
and the worker ID, process ID and sequence number begin. I then walk through
how to extract each field, draw a diagram of several machines generating
IDs and break down three IDs from my own generator.

One detail I like is that the first two IDs are 4,194,305 apart, even
though I generated them just one millisecond apart. In the layout I used,
the timestamp sits above 22 other bits. One millisecond adds 4,194,304
to the ID, and the sequence counter adds the extra one.

## Looking back

This was my first time putting together a technical document like this.
I learned how to draw diagrams with TikZ and how much easier a long string
of bits is to read once you give each field its own color.

I kept the C generator deliberately simple so the bit operations were easy
to follow. I also mixed up two things in the section on 2038. The Year 2038
problem concerns signed 32-bit Unix time in seconds. A Snowflake timestamp
runs out of space on its own schedule, depending on how many bits it uses,
the unit of time and the starting date.

I finished what I set out to do, and I've kept the original document here
as I wrote it. I'm still proud of it.
