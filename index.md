---
layout: default
---
<h1>Nomelif</h1>
<p class="lead">{{ site.description }}</p>

I came to art through a question I have never managed to put down, which is what remains of a person once they are no longer there to explain themselves. I don't think it is a gloomy question. Most of what I love was made by people whose names I will never know, and yet when I stand in front of a wall they raised or a face they painted, I feel that somebody is still speaking, patiently, and that it is my turn to listen. I would like to make things that can do this for someone else one day.

This is why I keep returning to the old myths. I don't read them as stories about gods, because the longer I stay with them the more they seem to be about an hour that everybody knows, when something is taken from you and you have to go down after it without any promise that you will come back. In almost all of them the one who returns does not bring what they went looking for. They bring something smaller and stranger, and it turns out to be the thing that other people needed. I find a great deal of comfort in that, and I suspect that making a work is a modest version of the same journey.

I am drawn to materials that are slower than I am, such as wax, metal, wood, earth and pigment. They were here long before me and they have their own opinion about what can be done with them, so working with them begins with paying attention. We live among images that appear in a second and are gone in the next, and I use them like everyone else, but they rarely ask anything of me. A thing made by hand carries the hours that went into it, along with the doubts and the corrections, and I believe that we feel those hours even when nobody tells us about them.

I also believe that a work is not finished when the artist puts down the tools. It is finished later, and many times over, whenever someone stops in front of it and brings their own life to it. For that reason I care less about being understood than about leaving enough room for another person to enter. If there is an idea behind everything I hope to do, it is probably this one: what we find in the dark is not really ours to keep, and it only becomes worth the trouble when we give it away.

I was away from art for a while, and coming back to it has felt a little like coming back to life. In many ways I am beginning again, and I would rather say so than pretend otherwise. There are no finished works to show here yet, only drawings, notes, and a house for art that I am slowly building under the name ĪMURU. I am learning to be patient with this stage, because I have come to think that the time before a work exists belongs to the work as well. When there is something that can stand on its own, I will put it here and say very little about it.

{% if site.posts.size > 0 %}
<h2>Works and notes</h2>
<ul class="posts">
{% for post in site.posts %}<li><a href="{{ post.url }}">{{ post.title }}</a><span class="date">{{ post.date | date: "%-d %b %Y" }}</span></li>
{% endfor %}</ul>
{% endif %}
