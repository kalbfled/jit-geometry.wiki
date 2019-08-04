# Frequently Asked Questions

## How does this compare to Google [Stadia](https://www.youtube.com/watch?v=k-BbW6zAjL0)?

When you play a 3D game installed on your computer, a game engine renders the video frames and displays them on your screen.  My understanding of Stadia is that it is the gaming incarnation of [software-as-a-service](https://en.wikipedia.org/wiki/Software_as_a_service).  Google does the game engine processing on their servers, and they stream the video to you.

My visibility precomputation approach and Stadia are complementary; they might be used together.  Precomputing visibility and culling unseen polygons might reduce the game engine's overdraw penalty (see below), thereby lightening the load on Google's servers or allowing them to generate higher resolution frames in the same time interval.  Google, call me. :)

## What is the overdraw problem?

The Cliff notes version is that unseen polygons in a scene still contribute to the render time.  For more information, see [here](https://developer.android.com/topic/performance/rendering/overdraw) and [here](https://en.wikipedia.org/wiki/Z-buffering).

## Game engines, such as Unreal Engine, already perform occlusion culling using spatial hierarchies.  How is visibility precomputation different?

My understanding . . . (please upgrade me if I'm wrong) . . .

They are solving a different problem.  If one object in a scene completely occludes another object from a given point of view, the geometry in the more distant object will not be considered while rendering a frame.  However, if the more distant object is only partially occluded, it will still contribute to overdraw.  In either case, occluded polygons of the nearer object will contribute to overdraw.

Spatial hierarchies work on objects.  Visibility precomputation works on polygons.

## Minecraft loads scene data when I need it.  How is visibility precomputation different?

My understanding is that Minecraft is culling objects, not polygons, in a manner greatly simplified by limiting the world to blocks.  The overdraw problem remains.  Mojang, call me. :)

## When I play World of Warcraft (WoW), updates to the world download in the background.  How is visibility precomputation different?

My understanding is that WoW changes don't take effect until the next time you log in again.  It's not a "hot swap," but it could be with an on demand approach wherein new content replaces cached content.  Blizzard, call me. :)

## Are you a game developer?

No.  I am a professional software engineer, but I have not worked in the game industry.  I want to work with game developers to see if my method for precomputing visibility can be useful for commercial games.

The basic service I hope to offer is to precompute which 3D faces in a scene are visible from an arbitrary volume or surface.  (Or point, but that is trivial.)

## Does this only work with glTF?

No.  My patent pending process, as I implemented it, works with many common 3D formats: obj, stl, etc.  I can input one format and output another.