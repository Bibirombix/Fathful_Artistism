Там всё внизу написано.
Нет не всё.
Нам нужен вострый нож, и похоже он не теряет актуальности даже с [[addon]]s. Тем более после того, как его наточили в каком-то обновлении.

Резать лишь выделенное: Shift+K
~~резать тщлен~~ X-Ray: V, 
~~мерить тщлен~~ Measurement: S
~~выравнивать тщлен~~ Angle snapping: A (double for tweak between screen/relative), set angle by numeral buttons.
Заloopить: Dbl-LMB
Новый кат: RMB
Midpoint snap: Shift
Ignore snapping: Ctrl
Cut throught (perspective depended): C
Constraining by axis, actually by the axes buttons themselves.

[[Tool]]

#### Непонятные органичения
##### Duplicate Vertices[](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/mesh/knife_topology_tool.html#duplicate-vertices "Permalink to this heading")

If you experience problems where duplicate vertices are being created by cuts, this is often caused by too large a near/far clipping range.

Try increasing the _Clip Start_ to avoid this problem, see [Depth Troubleshooting](https://docs.blender.org/manual/en/latest/troubleshooting/3d_view.html#troubleshooting-depth) for details.

##### Unconnected Cuts[](https://docs.blender.org/manual/en/latest/modeling/meshes/editing/mesh/knife_topology_tool.html#unconnected-cuts "Permalink to this heading")

Cuts that begin or end in the middle of a face, will be ignored.

_This is constrained by the kinds of geometry Blender can represent_