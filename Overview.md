**DeSTIN( Deep Spatio Temporal Inference Network)**

DeSTIN is a discriminative deep learning architecture that combines concepts from unsupervised learning for dynamic pattern representation together with Bayesian inference.
Each node models the inputs by means of clustering and simple dynamics modeling while it constructs a belief state over the distribution of sequences using Bayesian inference.

There remains a need for an architecture that can represent temporal information with the same ease in which spatial structure is discovered. In DeSTIN the spatiotemporal dependencies that exist within the observations are modeled inherently in an unguided manner. Each node in the hierarchy models the inputs by means of clustering and simple dynamics modeling, while it constructs a belief state over the distribution of sequences using Bayesian inference.

**Architecture**

The architecture contains a hierarchy of layers whereby each layer consists of multiple instantiations of an identical circuit or node. Each node observes and learns to represent a temporal sequence of patterns. The lowest layer of the hierarchy processes temporally changing input data, such as image pixels, and over time continuously constructs a belief state that attempts
to characterize the sequences of patterns viewed. The second layer, and all those above it, receive as input the belief states of nodes at their corresponding lower layers, and attempt to construct belief states that capture regularities in their inputs. The architecture thus forms as outputs at each node
hierarchical belief states across all its layers which captures both spatial and temporal regularities in the data - a novel, key advantage over existing deep learning schemes. These outputs
can be fed to a supervised learning algorithm (such as a neural network) to perform classification. In addition, since each node is identical, the architecture can be mapped to parallel computational platforms such as graphics processing units. The overall processing is simple and does not rely on large amounts of memory which makes it tractable for hardware-oriented approaches as well. Each node in DeSTIN maps its current belief and observation to a new belief state that thus reflects a longer temporal pattern or sequence. Finally, feedback from the upper-layer (or parent) node is received and utilized in the formulation of the belief state.

The belief state inherently captures both spatial and temporal information and these two constructs are the main items which must be learned from the data. The former is learned using online clustering, while the latter is learned from experience by adjusting of the parameters with
each transition from previous state to the next state.

The online clustering algorithm is the core of the learning process for each node and includes constructs for improving performance and modulating the learning rate. The basic clustering algorithm uses the winner-take-all (WTA) competitive learning approach, however the
centroids are continuously updated online based on the input observations. Since the goal is to produce a system which can scale efficiently with simple hardware, it is assumed the system
cannot iterate with the entire data set in memory while converging to the cluster centroids. Also, a finite, fixed number of centroids are assumed. In competitive learning clustering algorithms the learning rate is often adjusted to allow trade offs between faster learning in early phases of iterations and stability in later phases. Typically the learning rate is adjusted so that it is monotonically decreasing, for example a decaying exponential with the decay as a function of iteration. Another option is to choose a constant learning rate.

A set of metrics of interest are the mean and standard deviation of the changes made in the centroids over time which can indicate that the centroids have reached a relatively stable point, as the mean should reach some constant or near constant value while the standard deviation gives a measure
of the spread of the vectors that are drawn to that centroid. A function of these two values generates a single value which can be used to either adjust the learning rate or terminate clustering. 
