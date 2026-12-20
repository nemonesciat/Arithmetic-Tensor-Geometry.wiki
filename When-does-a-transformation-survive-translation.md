**Follow-up.** [[Paper XXIV The cost of making a diagram commute]] asks how much information repairs the square permanently. Start with [[Predicting and maintaining a record]].

Imagine applying a visual style to an image and then asking a viewer to describe the result. Could we instead transform the original description and obtain the same answer?

Let $T$ act on images, let $h$ retain a description and let $U$ act on descriptions. The required square is $h\circ T=U\circ h$. The exact test is

$$
h(x)=h(y)\quad\Longrightarrow\quad h(Tx)=h(Ty).
$$

If this holds, define $U(hx)=h(Tx)$. The compatible operations respect identities and composition. For many types of objects, a family of such commuting squares can constitute a natural transformation between two functorial interpretations. A name such as Van Gogh may instead index a family of operators with no exact correspondence.

**A small obstruction.** Retain only average intensity. The images $(0,1)$ and $(1/2,1/2)$ look identical to this instrument. Squaring each intensity changes their means to $1/2$ and $1/4$. Any prediction from the old mean alone incurs absolute error at least $1/8$ on one case. The midpoint attains the bound on these examples. A second moment suffices for the next mean. Preserving a whole sequence of questions is more demanding.

For finite inputs and scalar descriptions, the optimal unrestricted real-valued worst-case error is half the largest range of transformed values within one old description. With squared loss and a prior, the remaining average error is the expected conditional variance.

**A proposed experiment.** Choose a style instruction, a reference population and a measurable description such as perceived movement. Match images on the original rating, apply the same specified image operation and measure variation within each matched group. Repeat with orientation and contrast features. This tests whether the extra representation makes translation more reliable. A visual style or artistic name does not imply a psychological diagnosis.

[Coecke, Sadrzadeh and Clark](https://arxiv.org/abs/1003.4394) and [Bradley and coauthors](https://arxiv.org/abs/1811.11041) supply compositional semantics precedents. [Gatys, Ecker and Bethge](https://arxiv.org/abs/1508.06576) give an implementation of neural style transfer. See [[Paper XXIII Can internal observers tell two worlds apart]], p. 18 and [Lean descent and composition](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/JointSelection.lean).
