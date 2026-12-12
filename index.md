---
layout: home.liquid
date: git Last Modified
pageTitle: Welcome to the Mind Swamp
subtitle: I'm Allan, a sleep-deprived computer science and electrical engineering student at the University of Western Australia (UWA). Here you will find my scattered notes and thoughts.

quoteText: I'm an egotistical bastard, and I name all my projects after myself. First 'Linux', now 'Git'.
quoteSource: Linus Torvalds

currentlyReading: "Nothing much..."
currentlyPlaying: "Cobalt Core, Slay the Spire 2, Root"
currentlyWatching: "Cowboy Bebop, Ranma 1/2"
---

## Uni & Work
<ul>
{%- assign posts = collections['uni & work'] | sort: "date" | reverse -%}
{%- for post in posts -%}
    <li>
        <em><b>
                <a href="{{ post.url }}">{{ post.data.pageTitle }}</a>
        </b></em>
    </li>
{%- endfor -%}
</ul>

## Personal Projects
<ul>
{%- assign posts = collections['projects'] | sort: "date" | reverse -%}
{%- for post in posts -%}
    <li>
        <em><b>
                <a href="{{ post.url }}">{{ post.data.pageTitle }}</a>
        </b></em>
    </li>
{%- endfor -%}
</ul>

## Fun & Games
<ul>
{%- assign posts = collections['fun & games'] | sort: "date" | reverse -%}
{%- for post in posts -%}
    <li>
        <em><b>
                <a href="{{ post.url }}">{{ post.data.pageTitle }}</a>
        </b></em>
    </li>
{%- endfor -%}
</ul>
