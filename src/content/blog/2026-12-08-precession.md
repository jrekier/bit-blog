---
title: "Keeping time between the solstices"
description: "Adding the solstices to the equinoxes lets us measure how fast the Earth's perihelion moves, using nothing but the lengths of the seasons."
tags: ['math', 'physics', 'astronomy']
author: jerem.
pubDate: "December 08 2026"
---

In [a previous post](/bit-blog/posts/2026-03-05-kepler/), I used the fact that there are more days between spring and fall than between fall and spring to compute the eccentricity of the Earth's orbit. To get the number right, I needed one extra ingredient: the *longitude of the perihelion* $\varpi\approx103^\circ$, which tells us where on its orbit the Earth is closest to the Sun, measured from the direction of the spring equinox. I took that value for granted. I also left a loose end: the number of days between the equinoxes slowly drifts down over the years, which I blamed on $\varpi$ changing in time.

Today I want to tie that loose end. We can do so by adding solstices to our computation.

Let's go back to Kepler's second law. Last time, we only needed ratios of areas, so we could be a little sloppy with the constants. This time we want actual durations, so let's be careful. The whole ellipse has area $\pi a b$, and the Earth sweeps it in one year $T$. The time it takes to sweep any other area $A$ is therefore
$$
\begin{equation}
\Delta t=T\,\frac{A}{\pi a b}=\frac{T}{2\pi a b}\int r^2~d\nu.
\label{eq:kepler2}
\end{equation}
$$
Plugging in the same expansion as last time, $r^2\approx a^2(1-2e\cos\nu)$, and using $b\approx a$ (the difference is of order $e^2$), we get the formula for the time it takes to go from a true anomaly $\nu_1$ to $\nu_2$:
$$
\begin{equation}
\Delta t\approx\frac{T}{2\pi}\Big[\nu-2e\sin\nu\Big]_{\nu_1}^{\nu_2}.
\label{eq:dt}
\end{equation}
$$
The first term is what you would get on a circle. The second is the correction that modulates the Earth velocity around its orbit.

Now, let's adapt the figure of the previous post to include all four seasons.

![the four seasons on the orbit](../../assets/posts/orbit-four-seasons.png)

The angle $\varpi$ is measured from the spring equinox direction to the perihelion. That direction points to where the *Earth* is at the fall equinox. So, from the Earth's perspective, we see the Sun on the opposite side of the sky on that day. From the figure, the true anomalies of the fall equinox, winter solstice, spring equinox and summer solstice are $-\varpi$, $\pi/2-\varpi$, $\pi-\varpi$ and $3\pi/2-\varpi$.

Feeding these into Eq.$~\eqref{eq:dt}$, one quarter turn at a time, gives the arc-length of each colored section in units of time:
$$
\begin{equation}
\begin{aligned}
S_\text{spring}&=\frac{T}{4}+\frac{T}{\pi}\,e\,(\sin\varpi+\cos\varpi),\\
S_\text{summer}&=\frac{T}{4}+\frac{T}{\pi}\,e\,(\sin\varpi-\cos\varpi),\\
S_\text{fall}&=\frac{T}{4}-\frac{T}{\pi}\,e\,(\sin\varpi+\cos\varpi),\\
S_\text{winter}&=\frac{T}{4}-\frac{T}{\pi}\,e\,(\sin\varpi-\cos\varpi).
\end{aligned}
\label{eq:seasons}
\end{equation}
$$
Each season is a quarter of a year, give or take a correction proportional to $e$. All four corrections add up to zero, as they should.

Now we can cut the orbit in two halves in two different ways: along the line of the equinoxes, or along the line of the solstices. Both lines go through the Sun.

![equinox and solstice splits](../../assets/posts/orbit-two-splits.png)

The equinox cut gives back the result of the previous post:
$$
\begin{equation}
X\equiv\frac{(S_\text{spring}+S_\text{summer})-(S_\text{fall}+S_\text{winter})}{T}=\frac{4e\sin\varpi}{\pi}.
\label{eq:X}
\end{equation}
$$
The solstice cut gives the new piece:
$$
\begin{equation}
Y\equiv\frac{(S_\text{winter}+S_\text{spring})-(S_\text{summer}+S_\text{fall})}{T}=\frac{4e\cos\varpi}{\pi}.
\label{eq:Y}
\end{equation}
$$
These can be seen as two components of a vector of length $4e/\pi$ pointing toward the perihelion. From this, we get:
$$
\begin{equation}
e=\frac{\pi}{4}\sqrt{X^2+Y^2}~~~\text{and}~~~\tan\varpi=\frac{X}{Y}.
\label{eq:inverse}
\end{equation}
$$

Let's plug some numbers. The four seasons currently last about $92.76$, $93.65$, $89.84$ and $88.99$ days (spring, summer, fall, winter), for a total of $T=365.24$ days. This gives $X=7.58/365.24=0.0208$ and $Y=-1.74/365.24=-0.0048$. The negative sign of $Y$ tells us that winter to summer is faster than summer to winter, so the perihelion is on the winter side, and $\varpi$ lies between $90^\circ$ and $180^\circ$. Using Eq.$~\eqref{eq:inverse}$, we find:
$$
e\approx0.0167~~~\text{and}~~~\varpi\approx102.9^\circ.
$$
Bang on, both of them! And this time, we did not have to borrow the value of $\varpi$ from anybody.

The same trick works for how $\varpi$ and $e$ change in time. Taking the time derivative of Eqs.$~\eqref{eq:X}$ and $\eqref{eq:Y}$ gives:
$$
\begin{equation}
\dot X=\frac{4}{\pi}\left(\dot e\sin\varpi+e\,\dot\varpi\cos\varpi\right)~~~\text{and}~~~\dot Y=\frac{4}{\pi}\left(\dot e\cos\varpi-e\,\dot\varpi\sin\varpi\right),
\label{eq:XYdot}
\end{equation}
$$
which we can solve for the two unknowns:
$$
\begin{equation}
\dot\varpi=\frac{Y\dot X-X\dot Y}{X^2+Y^2}~~~\text{and}~~~\frac{\dot e}{e}=\frac{X\dot X+Y\dot Y}{X^2+Y^2}.
\label{eq:rates}
\end{equation}
$$
In words: the change of direction of the vector $(Y,X)$ gives the motion of the perihelion, and its change of length gives the change in eccentricity.

Now let's take the same kind of data as in the first figure of the previous post: the dates of the equinoxes and solstices for 1977–2026 (I computed them with the astropy library). Each year gives four seasons, and Eq.$~\eqref{eq:inverse}$ turns them into one value of $\varpi$. The blue points in panel (a) of the figure below show the result: $\varpi$ climbs steadily, and a straight-line fit gives:
$$
\dot\varpi\approx64\pm2''~\text{per year}.
$$
What if we had kept to the equinoxes? Then we only have $X$, and we must hold $e$ fixed to get $\varpi$ out of Eq.$~\eqref{eq:X}$. That's the orange points: they scatter five times more, and the fit gives $88\pm11''$ per year. The first problem is the scatter. Right now, $\varpi\approx103^\circ$ is close to $90^\circ$, where $\sin\varpi$ barely changes, so the equinoxes are almost blind to the motion of the perihelion: in Eq.$~\eqref{eq:XYdot}$, $\dot\varpi$ comes with the small factor $\cos\varpi\approx-0.22$ in $\dot X$, against $\sin\varpi\approx0.97$ in $\dot Y$. The second problem is the bias. The eccentricity is slowly shrinking, which also shortens the time between spring and fall, and holding $e$ fixed blames all of it on $\varpi$. With the solstices, Eq.$~\eqref{eq:rates}$ separates the two effects for free.

![perihelion from the seasons](../../assets/posts/perihelion_from_seasons.png)

But there is a catch. Those dates are not measured: they are computed from a model of the solar system and a model of the Earth's rotation, and the precession of the Earth's axis is one of the inputs. The same goes for any database of equinox dates, including the one behind the first figure of the previous post. So the $64''$ is, to a large extent, what someone else put in.

So let's use observations instead. Around 130 BC, Hipparchus measured spring to last $94\tfrac{1}{2}$ days and summer $92\tfrac{1}{2}$ days, with a year of $T=365\tfrac{1}{4}-\tfrac{1}{300}$ days. That is enough: the sum and difference of the first two lines of Eq.$~\eqref{eq:seasons}$ give:
$$
\begin{equation}
\begin{aligned}
S_\text{spring}+S_\text{summer}-\frac{T}{2}&=\frac{2T}{\pi}\,e\sin\varpi\\
S_\text{spring}-S_\text{summer}&=\frac{2T}{\pi}\,e\cos\varpi.
\end{aligned}
\label{eq:hipparchus}
\end{equation}
$$
The left-hand sides are $4.38$ and $2$ days, and $2T/\pi=232.5$ days, so
$$
e\approx0.021~~~\text{and}~~~\varpi\approx65.4^\circ.
$$
In about $2130$ years, the perihelion therefore moved from $65.4^\circ$ to $102.9^\circ$:
$$
\dot\varpi\approx\frac{37.5^\circ}{2130~\text{yr}}\approx63''~\text{per year},
$$
or a full turn in about $21\,000$ years. Rounding to half a day alone would make this uncertain by only $\pm4''$ per year. But a solstice is hard to time by eye, because the Sun barely moves north or south around that date. If Hipparchus' solstices were off by half a day, the uncertainty grows to about $\pm19''$ per year.

A thousand years later, around AD 880, al-Battani did it all again from al-Raqqa, with much better instruments. He measured spring to last $93$ days and $14$ hours, and summer $93$ days and $\tfrac{3}{4}$ of an hour, with a year of $365.2406$ days (Nallino's edition of his *Zij*, vol. I, pp. 43 and 212, as quoted by J. Ajdler). The left-hand sides of Eqs.$~\eqref{eq:hipparchus}$ are now $3.99$ and $0.55$ days, so
$$
e\approx0.0173~~~\text{and}~~~\varpi\approx82.1^\circ.
$$
His autumn equinox of 882 is within about half an hour of modern values, and his seasons look good to an hour or two. So his $\varpi$ is good to about $\pm2.4^\circ$, five times better than Hipparchus'. On his own, al-Battani gives $(102.9^\circ-82.1^\circ)/1120~\text{yr}\approx67\pm8''$ per year. A straight line through all three epochs, each weighted by its uncertainty, gives (panel b):
$$
\dot\varpi\approx66\pm7''~\text{per year}
$$

The expected value is the sum of two effects: the precession of the Earth's axis, $50.3''$ per year, which moves the equinoxes, and the pull of the other planets on the orbit, $11.6''$ per year, which moves the perihelion. Together, that is $61.9''$ per year, well within our error bar. Not bad for two sets of observations made by eye, a thousand and two thousand years ago!

The seasons only see the angle between the equinoxes and the perihelion, so they can never separate the two effects. That takes a reference that moves with neither, the stars, and another post.
