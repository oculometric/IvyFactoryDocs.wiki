# Growing Carefully, Topiary

If you want to control exactly how your ivy grows, you can try this. Start by setting `Branch tries` down to 10, `Segment tries` to 10 and also `Depth limit` quite low, 10-15. `Grow ivy`. Now increase `Depth limit` to 20 or so, and `Extend ivy`. Try pruning away any unwanted segments by selecting vertices in edit mode, deleting them, then running `Prune disconnected`. Now increase the depth limit again, maybe to 30 now, and `Extend ivy` again. Repeat as necessary.

# Moderating Weights

Unless you want just absolute spiky chaos, it's usually a good idea to have your weights set in moderation, with `Direction weight` being the greatest. Unless you want to end up with 'just growing straight up' sorta situation, working with `Direction weight` as your primary weight is a good idea.
However, if you did want to go super-extreme, here's what normal weights vs `Gravity weight=1` looks like:

![Screenshot 2023-03-20 121135](https://user-images.githubusercontent.com/32058792/226336324-e345ce68-1277-4287-a4a2-6cd73b55cddb.jpg)

And here's what normal weights vs `Random weight=1` looks like:

![Screenshot 2023-03-20 121330](https://user-images.githubusercontent.com/32058792/226336566-05f8aef6-06c3-4641-bd84-2ece1ab97537.jpg)

Balancing these weights can give vary varied results, so try out different combinations.