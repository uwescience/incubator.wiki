**Lead:** Marina Meila, Statistics

We have accomplished the following:

* [Emb] We reimplemented in python the core Diffusion Maps/Laplacian
  Eigenmaps family of algorithms. In the process we changed some of
  the default choices in the algorithm to align them with the more
  recent advances in the field. In particular, replace the
  "nearest-neighbor" neighborhood graph with the "radius" neighborhood
  graph, and implemented a variety of choices for the computation of the
  Laplacian in a unified way.

* [Metric] Metric learning, an entirely new module for estimating the
  distortion in the embedding space was implemented.

  Both implementations were implemented and tested on sparse matrices,
  with dense matrices as a backup option.

* [Sim] FLANN, an efficient approximate neighborhood graph package,
  representing the state of the art in this respect was incorporated
  in the software. This, together with the uniform sparse internal
  representation represents a promise that Sim and Emb are now
  scalable. Benchmark tests are yet to be performed though, in order
  to asses the performance gain.

  A question not yet answered, and which may further enhance the
  scalability, is whether to stay with arpack for an eigensolver or to
  search for a different one. This is an issue on which advice from
  the incubator staff will be particularly welcome.

* We have also started work towards the last milestone. A
  visualization tool is implemented in a pilot version, and the main
  components needed for estimating the intrinsic dimension are in place.

  What remains to be done is: testing, benchmarking, visualization of
  astronomical spectra data, and preliminary determination of
  intrinsic dimension. Very desirable, to be done if time: adding the
  Isomap embedding method, analysis of ECoG data.


### Experience with the Incubator project

I was very enthusiastic about the Incubator project from the very
beginning and I am not less so now. A project is getting done which
would have otherwise been postponed, maybe indefinitely. From my
discussions with Jake Vanderplass, it appears that the project is even
more timely than I was suspecting, since use of manifold learning in
astronomy is gaining ground fast.

I got help from all the escience staff on one occasion or another, and
occasionally working in a group setting was stimulating and
fun. Getting to know the other participants and their projects was
great! Thank you for the social on opening day!

My experience is singular, in that because of my teaching schedule, I
cannot participate on both Tuesdays and Thursdays. I think that I
would have profited even more from the incubator experience if I
could. However, I also found that while some parts of the project are
better done in a group setting, others require a quiet place. (Given
my schedule, I did not miss a quiet place!). However, if this
Incubator is to be expanded, and I hope it will be, providing some
private space for the participants should be envisioned.