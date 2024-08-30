I trialed Starlink for 30 days.

Starlink is one of the very coolest pieces of technology I've seen in a long time. 

6000+ low earth orbit satellites. 
which use [solar energy driven ion thrusters](https://x.com/SpaceX/status/1629948869239873538?s=20)
to boost themselves so they stay in orbit. 

They also supposedly use point-to-point lasers to communicate, not basic radios. 
But the notion that you can have thousands of satellites flying around in low orbit, and they can aim and hit each other with communications lasers, and... this is reliable? 

Whoa. 

These satellites aren't just following perfect circles around the earth mind you. 
They're wobbling all over the place due to the earth's gravity field having all sorts of anomalies in it. 
(Falmouth's own [Carl Bowin](https://www.google.com/search?=Carl+Bowin+Gravity+anomaly&rlz=1C1GCEA_enUS1056US1056&oq=Carl+Bowin+Gravity+anomaly&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIJCAEQIRgKGKABMgkIAhAhGAoYoAEyCQgDECEYChigATIJCAQQIRgKGKAB0gEIODkxMGowajeoAgiwAgE&sourceid=chrome&ie=UTF-8) was among the first to study this gravity anomaly stuff. Hi Carl!)

So SpaceX has really done something super cool with Starlink.

Starlink is also NOT the same as the prior-gen _satellite internet_ providers: Viasat and HughesNet.

Do NOT confuse Starlink Internet with Viasat or Hughes satellite Internet. 

Hughes and Viasat need to come up with new stuff. 
They'd better because their current offerings are based on [geosynchronous orbit](https://en.wikipedia.org/wiki/Geosynchronous_orbit) satellites. 
Those are very far from the earth. 
22236 miles to be precise. 
That matters because even at the speed of light distances like that take noticeable time. 

You click on the internet, or say something into your Zoom conference, and the signal goes 22236 miles up, 22236 miles back down, and that's if you are directly under the satellite and at the equator.
Then your packet is at the Viasat ground station. Now it hits the regular internet. 
But the speed of light is 186,000 miles per second, and 44,472 miles to the satellite and back is not quite 1/4 of a second delay. 
This is way too much delay for any sort of reasonable Internet access. 
Plus, getting satellites up to geosynchronous orbit is not easy, so there aren't very many of them.
So all their customers' internet bandwidth is going to/from just a small handful of satellites. 
They have 12 total, 4 are over the United States. 

Starlink uses 6000-ish very low orbit satellites. They are at most a few hundred miles up. 
Let's say 350 miles. So 700 round trip. That's 3.7 milliseconds by my calculations,
which is a negligible as a fraction of the amount of time it takes 
for routing your Internet traffic on the earth's surface. 

My real-world [ping test](https://ping-test.net/) of Starlink showed that the round trip traffic delays are typical. 
Nothing seems to be added by their satellites. 
The [packet loss tests](https://packetlosstest.com/) are also clean.

That is, so long as you deal with the big Starlink problem: *_Trees_*.

# TREES

Starlink comes with a nice flat white antenna:

<img src="https://i.pcmag.com/imagery/articles/04CZJOGDZLk4If0UkGK0tYj-1.fit_lim.size_1600x900.v1700230869.jpg" width="400"/> 

I figured I would plop this in my back yard and whoosh, super high-tech internet. 
But, reality.... this antenna requires a 100 degree cone of open sky above it. 

Now, my house is in the middle of a nice big lot, with a decent front and back lawn surrounding it. 
After the lawn it's trees. 

Turns out, everyplace on my lawn, trees interfere with the cone of sky from the antenna. 
They give you a cool phone app so you can see what the sky looks like from their antenna.

The only place easy for me to get at, where I could get the starlink antenna to work:

<img src="https://private-user-images.githubusercontent.com/1524099/363365582-ba57eca0-07bf-4503-ac63-91703615db57.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjUwNjIzMTQsIm5iZiI6MTcyNTA2MjAxNCwicGF0aCI6Ii8xNTI0MDk5LzM2MzM2NTU4Mi1iYTU3ZWNhMC0wN2JmLTQ1MDMtYWM2My05MTcwMzYxNWRiNTcuanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDgzMCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA4MzBUMjM1MzM0WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9MTFjMDdhMWE0YzM4ZGM4MTM3NmY3MzhkY2JiOWRjYWNmNjg5OGYyMmUzMmRkYzIxZTliOTYxZDY0OTc4MWMxNSZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.5OJ6ItCulQ9eAHNP9loco8-pEuDaFLXmJpGXgQBZMZI" width="400"/>

I hope you can see it up there on the lower part of the roof below my solar panels. 

This works great. Here's the Starlink app showing me what it's view of the sky looks like:

<img src="https://private-user-images.githubusercontent.com/1524099/363366008-896efb5b-9df9-4b2a-ba8a-c21c4123f2d2.jpg?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MjUwNjI1MDcsIm5iZiI6MTcyNTA2MjIwNywicGF0aCI6Ii8xNTI0MDk5LzM2MzM2NjAwOC04OTZlZmI1Yi05ZGY5LTRiMmEtYmE4YS1jMjFjNDEyM2YyZDIuanBnP1gtQW16LUFsZ29yaXRobT1BV1M0LUhNQUMtU0hBMjU2JlgtQW16LUNyZWRlbnRpYWw9QUtJQVZDT0RZTFNBNTNQUUs0WkElMkYyMDI0MDgzMCUyRnVzLWVhc3QtMSUyRnMzJTJGYXdzNF9yZXF1ZXN0JlgtQW16LURhdGU9MjAyNDA4MzBUMjM1NjQ3WiZYLUFtei1FeHBpcmVzPTMwMCZYLUFtei1TaWduYXR1cmU9N2ZjNjMxYzE3YjVkMTlkYzM0MWQzMjliZDkxNjdmNzI1YTY3YjNlY2YzZDZiZTQzOGMzMGQxMDQxZjU0NTY4YiZYLUFtei1TaWduZWRIZWFkZXJzPWhvc3QmYWN0b3JfaWQ9MCZrZXlfaWQ9MCZyZXBvX2lkPTAifQ.DsENQn3P2rbA7TwndqDckbQMiTA_uLyL23lAec8fM0s" width="200"/>


