I trialed Starlink for 30 days.

Starlink costs $90/month now, and it is one of the very coolest pieces of technology I've seen in a long time. 

6000+ low earth orbit satellites. 
which use [solar energy driven ion thrusters](https://x.com/SpaceX/status/1629948869239873538?s=20)
to boost themselves so they stay in orbit. 

They also supposedly use point-to-point lasers to communicate, not basic radios. 
But the notion that you can have thousands of satellites flying around in low orbit, and they can aim and hit each other with communications lasers, and... this is reliable? 

Whoa. 

These satellites aren't just following perfect circles around the earth mind you. 
They're wobbling all over the place due to the earth's gravity field having all sorts of anomalies in it. 
(Falmouth's own [Carl Bowin](https://www.google.com/search?=Carl+Bowin+Gravity+anomaly&rlz=1C1GCEA_enUS1056US1056&oq=Carl+Bowin+Gravity+anomaly&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIJCAEQIRgKGKABMgkIAhAhGAoYoAEyCQgDECEYChigATIJCAQQIRgKGKAB0gEIODkxMGowajeoAgiwAgE&sourceid=chrome&ie=UTF-8) was among the first to study this gravity anomaly stuff. Hi Carl!)
So while 6000 is a lot of satellites, they're still far apart, bouncing around a bit, and yet they can aim lasers from one and reliably hit another one, or several (they have 4 lasers each). I would not have thought this would be possible.  

So SpaceX has really done something super cool with Starlink.

### What about those other _Satellite Internet_ companies?

Starlink is also NOT the same as the prior-gen _satellite internet_ providers: Viasat and HughesNet.

I have first hand experience of these as my daughter has HughesNet in southern TX, the Rio Grande valley, where there aren't good affordable internet options. 
Trying to work remotely from her house doesn't work at all. It's unusable. (I end up using my T-Mobile cell phone internet hotspot which works way better,  when it works that is.) 

Hughes and Viasat need to come up with new stuff. 
They'd better because their current offerings are based on [geosynchronous orbit](https://en.wikipedia.org/wiki/Geosynchronous_orbit) satellites. 
Those are very far from the earth. 
22236 miles to be precise. 
That matters because even at the speed of light distances like that take noticeable time. 

You click on the internet, or say something into your Zoom conference, and the signal goes 22236 miles up, 22236 miles back down, and that's if you are directly under the satellite and at the equator.
Then your internet packet is at the satellite ground station where it hits the regular terrestrial internet. 
But the speed of light is 186,000 miles per second, and 44,472 miles to the satellite and back is not quite 1/4 of a second delay. 
This is way too much delay for any sort of reasonable Internet access. We want 30ms delay, not 250ms. 
Plus, boosting satellites up to geosynchronous orbit is not easy, so there aren't very many of them.
So all their customers' internet bandwidth is going to/from just a small handful of satellites. 
They have 12 total (not a typo. 12), 4 are over the United States. Everyone in the USA sharing those.

And on top of this, you have to mount a dish antenna on your house.

### Starlink is entirely different

Starlink uses 6000-ish very low orbit satellites. They are at most a few hundred miles up. 
Let's say 350 miles. So 700 round trip. That's 3.7 milliseconds by my calculations,
which is a negligible as a fraction of the amount of time it takes 
for routing your Internet traffic on the earth's surface. 

My real-world [ping test](https://ping-test.net/) of Starlink showed that the round trip traffic delays are typical. 
Nothing seems to be added by their satellites. 
The [packet loss tests](https://packetlosstest.com/) are also clean.

That is, so long as you deal with the big Starlink problem: *_Trees_*.

## Trees vs. Rooftops

Starlink comes with a nice flat white antenna:

<img src="https://i.pcmag.com/imagery/articles/04CZJOGDZLk4If0UkGK0tYj-1.fit_lim.size_1600x900.v1700230869.jpg" width="400"/> 

I figured I would plop this in my back yard and whoosh, super high-tech internet. 
But, reality.... this antenna requires a 100 degree cone of open sky above it. 

Now, my house is in the middle of a nice big lot, with a decent front and back lawn surrounding it. 
After the lawn it's mature trees. Should be no problem right?

Turns out, everyplace on my lawn, trees interfere with the cone of sky from the antenna. 
Starlink comes with a cool phone app so you can see what the sky looks like from their antenna.
I have a pretty big yard, so this was surprising to me. Everyplace I tried it, big sections of sky
were blocked by trees.

The only place where I could get the starlink antenna to work:

<img src="https://private-user-images.githubusercontent.com/1524099/363365582-ba57eca0-07bf-4503-ac63-91703615db57.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjUwNjIzMTQsIm5iZiI6MTcyNTA2MjAxNCwicGF0aCI6Ii8xNTI0MDk5LzM2MzM2NTU4Mi1iYTU3ZWNhMC0wN2JmLTQ1MDMtYWM2My05MTcwMzYxNWRiNTcuanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDgzMCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA4MzBUMjM1MzM0WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MTFjMDdhMWE0YzM4ZGM4MTM3NmY3MzhkY2JiOWRjYWNmNjg5OGYyMmUzMmRkYzIxZTliOTYxZDY0OTc4MWMxNSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.5OJ6ItCulQ9eAHNP9loco8-pEuDaFLXmJpGXgQBZMZI" width="400"/>

I hope you can see it up there on the lower part of the roof below my solar panels. 

This works great. Here's the Starlink app showing me what it's view of the sky looks like:

<img src="https://private-user-images.githubusercontent.com/1524099/363366008-896efb5b-9df9-4b2a-ba8a-c21c4123f2d2.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjUwNjI1MDcsIm5iZiI6MTcyNTA2MjIwNywicGF0aCI6Ii8xNTI0MDk5LzM2MzM2NjAwOC04OTZlZmI1Yi05ZGY5LTRiMmEtYmE4YS1jMjFjNDEyM2YyZDIuanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDgzMCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA4MzBUMjM1NjQ3WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9N2ZjNjMxYzE3YjVkMTlkYzM0MWQzMjliZDkxNjdmNzI1YTY3YjNlY2YzZDZiZTQzOGMzMGQxMDQxZjU0NTY4YiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.DsENQn3P2rbA7TwndqDckbQMiTA_uLyL23lAec8fM0s" width="200"/>

And, it really did work well. 200-ish mbps down, 25-ish up. Reliable clean signal. 

<img src="https://private-user-images.githubusercontent.com/1524099/363349617-eef478b5-041e-4bc6-86e4-ff5edc71240c.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjUwNTgxNDgsIm5iZiI6MTcyNTA1Nzg0OCwicGF0aCI6Ii8xNTI0MDk5LzM2MzM0OTYxNy1lZWY0NzhiNS0wNDFlLTRiYzYtODZlNC1mZjVlZGM3MTI0MGMuanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDgzMCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA4MzBUMjI0NDA4WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9YWE3YjRjZjBiNTE3OWIxOGM0MzZmMjhjMDA1NjRlNWUyYTU0ZmFkODFiYWFhOGZjMzJiMTQ5NGVhMWQ1MTVmNiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.qE_pqoghTENGDMoR_sPcr2q08HiDMmT4zAlEL0CFYI8" width="200"/>

Pretty cool. But... here's the rub:

I don't want to put it on my roof.

I am too old to be on my roof using ladders. I don't want to be calling people to check on my starlink antenna on my roof. 
Maintaining a house is costly enough. 
Plus, it would need to be mounted, which means screwing something into my roof or house as a mounting pole/bracket.

For some people this would be ok. If you live out west and have few trees around, sure. If you are willing to put it up on your roof great. 

It's still expensive at $90/month as internet goes, but for high quality service if you have no other choices, maybe that's ok. 

But if you don't want to put something on your roof then Starlink is just not going to be viable if you have trees around. 

I returned it and got my money back. 
