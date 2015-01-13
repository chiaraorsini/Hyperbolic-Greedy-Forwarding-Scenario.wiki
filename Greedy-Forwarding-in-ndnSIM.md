
The Greedy forwarding strategy implemented in this ndnSIM scenario accurately reproduce the behavior of the greedy routing tool that is provided along with the Hyperbolic Graph Generator (available [here](http://named-data.github.io/Hyperbolic-Graph-Generator/)). 
However, the success ratio results shown below highlights some differences between the two tools (here referred to as SA and ndnSIM respectively).

![a](https://github.com/chiaraorsini/Hyperbolic-Greedy-Forwarding-Scenario/blob/master/doc/sa_vs_ndn_vert.jpg)

The reasons behind these different behaviors depends on the following causes: 
* when multiple neighbors have the same hyperbolic distance from the destination, the current node has to pick a random neighbor, SA and ndnSIM implement this random extraction using two different techniques.
* in SA whenever a loop in path from the source to the destination is detected the packet is discarded, in ndnSIM loops are allowed.
* ndnSIM embeds a retry mechanism embedded, while SA relies on a single attempt.
* SA supports paths of any length (as long as no loops are presents), on the other hand ndnSIM embeds a timeout mechanism that is triggered when very long paths occur.

This latter comment is the reason why the ndnSIM success ratio in Spherical RGG	and Soft Spherical RGG (infinite gamma and finite temperature) is lower than the respective SA success ratio.


