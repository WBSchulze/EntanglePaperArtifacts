# Artifacts
## Disentangling Cuts on Surveillance Graphs

These are artifacts to support review for "Disentangling Cuts on Surveillance Graphs."

### Graph File Format:
{number of sources}:{edge list}

Vertices [0,numSources) are natural identity vertices for observations.

Vertices [numSources, 2*numSources) are natural identity vertices for responses.

For these graphs, each observation is paired with exactly one response: iObservation is paired with (iObservation + numSources).

### Simple Example:

2:[(0, 4), (1, 0), (3, 2), (4, 3)]

This graph has 2 vertices which are natural identities for observations: vertices 0 and 1.

It also has 2 vertices which are natural identities for responses: vertices 2 and 3.

The service set for 2 is [0], and the service set for 3 is [1].

4 is an additional identity vertex.

### Cut File Format:

{graph}:{disentangling cut}:{runtime in seconds}

If no disentangling cut was found, "None" will be written instead.

Where no cut was found:

2:[(0, 4), (1, 0), (3, 2), (4, 3)]:None:2.7894973754882812e-05

Where a cut was found:

2:[(0, 2), (0, 7), (1, 4), (1, 5), (1, 6), (2, 5), (3, 1), (3, 4), (3, 7), (4, 0), (4, 1), (4, 2), (4, 5), (5, 0), (5, 6), (6, 3), (6, 7), (7, 2), (7, 3), (7, 6)]:[(7, 6), (7, 2), (3, 4), (4, 2), (4, 0), (2, 5), (5, 0), (1, 5), (4, 5), (5, 6), (1, 4), (7, 3), (0, 7), (4, 1), (6, 7), (3, 1), (3, 7)]:6.866455078125e-05

In this experiment, the NP algorithm was limited to running for 10 seconds per graph.
