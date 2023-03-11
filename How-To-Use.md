Welcome to the BlenderVineGeneratorDocs wiki!

![image](https://user-images.githubusercontent.com/32058792/224482929-54bb64dc-be70-4277-8cfb-354a61cecbd9.png)

To get started, select the collection you want to grow the vine against, place the 3D cursor where you want the vine to grow from, then click 'Grow vine'. The Vine Generator panel can be found under the Tools menu in the 3D view.

![image](https://user-images.githubusercontent.com/32058792/224482944-be3cc3dd-0727-4771-8909-b3c3739f9c11.png)

If you want to grow your vine further, incrementally, you can select an existing vine (this works either in edit mode or object mode) and click 'Extend vine'. This will attempt to grow more branches off the existing geometry.


![image](https://user-images.githubusercontent.com/32058792/224482955-3b72ba3c-cb0c-48b3-9ddc-416913aa17c8.png)

If you don't like how a branch has grown, you can easily delete the vertex that connects it to the rest of the vine. By then clicking 'Prune disconnected', you can effectively prune unwanted branches. From there you're free to keep extending, pruning, etc as much as you like.

![image](https://user-images.githubusercontent.com/32058792/224482970-f1229884-8db8-47f2-a902-e820c3fcacd3.png)

The addon contains a range of parameters for control over how the vine grows. Here's a brief explanation of each one.

* **Objects** - the collection of objects to run the vine generator against. This needs to have at least one mesh in, since vines can only grow on mesh objects so far
* **Randomise seed** - ticking this will cause the seed for random branch growth to be randomised each time you grow or extend a vine. This means if you want to just experiment to see what shapes you get, you can easily do that without having to manually increment or change the seed each time
* **Random seed** - a number used to seed the random number generator which controls how branches grow. Changing this will completely change how a vine grows, but keeping it the same (as well as keeping other parameters and starting position the same) will produce an identical vine every time
* **Use additional raycasts** - if you're having trouble with the vine growing inside a mesh, which can happen with complex and overlapping sets of objects, you can enable this to turn on an extra few ray cast operations which should reduce the chance for the vine to grow inside objects. Turned off by default because it does increase the amount of time it takes to grow each new segment


* **Branch tries** - this is how many times a unique branch will be attempted. A unique branch means picking an existing vertex and trying to grow a continuous line of vertices out from it. Branches can terminate when the segment currently at its outer end cannot be placed, or under random chance conditions. Increasing this will increase the number of different branching paths of a vine
* **Segment tries** - this is how many attempts each segment will have to be placed before we give up and terminate the branch. Segments are placed randomly based on the direction of the previous segment, the direction of gravity, and a random direction, as well as random length. Increasing this means the vine will have a better chance of weaving it's way along complex surfaces and effectively increases how long individual branches will grow

Long story short, if you want a vine with many shorter branches, increase branch tries; if you want a vine with fewer longer branches, increase segment tries instead.


Weights determine how much influence different variables have over the direction a new segment will grow in. You can change each weight as much as you like, it's just the ratios between them that really matter.

* **Direction weight** - how much influence the previous segment direction has (if this = 1 and the other weights are zero, branches will grow out in a perfectly straight line)
* **Gravity weight** - how much influence the scene gravity direction has (if this = 1 and the other weights are zero, branches will grow directly up in the opposite direction of gravity)
* **Random weight** - how much influence the random direction has (if this = 1 and the other weights are zero, every segment will grow in a different direction to the last)
Balancing weights will allow you to control how erratic, how directional, and how light-hungry your vine will appear to be when it grows.


* **Segment mean length** - the average length of a new segment being placed. Making this bigger or smaller controls whether your vine will be large but with lower detail or smaller with more detail. Remember to get a vine of the same overall size with smaller segments you will end up with many, many more segments overall, dragging down performance
* **Segment length deviation** - this is a factor of the mean length, and determines by how much segment length can deviate from the mean, using a normal distribution, with this as the standard deviation. You shouldn't need to play with this too much, unless you want to keep all your branches as same-length as possible (in which case, reduce this to zero)
* **Privacy radius** - this controls how much branches will avoid one another. New segments will not grow if their distance to another vertex is less than this radius (they will try again with a different random direction, see above). Be careful when setting this as having it too high compared to segment mean length may mean that new segments' privacy radius includes their parents (thus they can never grow, or struggle), and having it too low compared to segment mean length may mean that new segments are able to grow over (across) existing segments (which you may or may not want). As such I'd recommend keeping it between the 0.5 times and 0.75 times the mean segment length
* **Surface offset** - controls how far off of the surface of an object vine segments grow. This helps keep the growth stable (i.e. prevents the vine from growing inside objects) as well as being useful if you're going to solidify the generated vine at some point (e.g. by making it a curve and giving it bevel depth, or using geometry nodes)
* **Depth limit** - how many segments a branch can grow until it gets clipped. Lowering this will give you a smaller vine, making it larger can allow you to limit the growth length of the vine approximately (i.e. your maximum branch length will be something close to depth limit multiplied by segment mean length). You can set it to zero to have no limit on branch growth. Bear in mind if you want to carefully control growth, by growing in steps, you can use this option to gradually grow further out from the root (by setting this to a value 'x', growing the vine, adding 1 to 'x', extending, pruning/modifying how you like, then adding to 'x' again, etc)


There's more than a few options. If you're trying to find the right settings, try just playing with one at a time until you know what does what.

Better still, all the data from generating the vine gets written into vertex attributes on the vine mesh. This is what allows you to extend the vine after the initial growth, but also exposes useful information for creating geometry node setups. You can use vine_norm to control leaf direction, vine_depth to control how thick or thin a stem/branch is, you could colour each vertex with fancy colours based on the vine_ind or vine_parent_ind.
![image](https://user-images.githubusercontent.com/32058792/224483066-0acc80ac-ddf6-45c3-b2e7-5686061403d7.png)

Happy growing.

![image](https://user-images.githubusercontent.com/32058792/224483090-2e2c29ff-0a18-4bb8-8c96-1c2eca824a33.png)
![image](https://user-images.githubusercontent.com/32058792/224483104-a50c38c6-d3a1-41a4-924a-e606d902dcdb.png)
![image](https://user-images.githubusercontent.com/32058792/224483114-36aaed8b-e281-43ff-beeb-b8711e6e4259.png)
