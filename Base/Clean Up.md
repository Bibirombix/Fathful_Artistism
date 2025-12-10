Mode: Edit Mode
Menu: Mesh ‣ Clean up

Decimate Geometry: скукожить/прорядить геометрию.
Не ужнто это и впрям полезный [[Tool]]? Наверное только для триангулированных моделей, ибо ломает [[Topology]].

Fill holes: Заполнить дырочки.

Make Planar Faces: Подтягивает вертексы, чтобы приблизить фэйсы в одну плоскость.

Split Non-Planar Faces: Разщепляет на две половинки фэйс, умудрившийся раскорячеться в разных плоскостьх.

Split Concave Faces: Расщепить полигон на два в месте вогнутости вертекса полигона, конкейв полигон это фэйс с вогнутым вертексом.

Delete loose: Удаляет лишнюю, не замкнутую сетку.

Degenerate Dissolve: Растворение дегенератов. А именно:
- Edges with no length.
    
- Faces with no areas (faces on a point or thin faces).
    
- Face corners with no area.

Merge by Distance: Похоже на [[Decimate]], но деструктивен.