If you've been googling for ivy generating addons for blender, you probably already know that blender has a built in `Add Curve: IvyGen` addon. You may have even tried it and, like me, decided it doesn't really cut it for anything other than a tiny demo-plant.

I wrote this addon because I wanted a better ivy generator, which would be more customisable and would look nicer when grown. Maybe I played too much [Cloud Gardens](https://store.steampowered.com/app/1372320/Cloud_Gardens/) for my own good. The main element of this 'nicer looking' requirement was that branches should be sufficiently aware of one another that they wouldn't just grow over one another in one massive clump (or at least, the user should be able to control that).

# Key Features

* Space-aware growth - branches avoid one another so as not to become overcrowded
* Highly customisable - lots of options to change how your ivy looks when it grows
* Smart surface growth - ivy branches use raycasts to make sure they don't end up growing through your target geometry, so your ivy should look good both from a distance and under closer inspection
* Multi-object targeting - you can select an entire collection of objects, and grow ivy over all of them automatically, without even having to apply modifiers
* Non-mesh targeting - ivy can grow over mesh, curve, surface, metaball, and even text objects, so you don't have to waste time applying geometry
* Iterative workflow - you don't just have to click 'Go!' and be done with it. You can pick up where you left off and extend existing ivy objects, and even prune them in edit mode
* Attractors - want your ivy to grow toward a particular goal? You can do that too
* Beautifying - automatically have a geometry node group applied which adds stems and leaves, making use of data available from the growing stage. Non-destructive, so even with the modifier you can keep extending your ivy to explore possibilities
* Fully documented - every option is explained to help you make the most of what IvyFactory has to offer

# Where can I get it?

IvyFactory is (or will be, very soon) available on BlenderMarket.