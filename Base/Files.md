#### Pack All Into .blend

Pack all used external files into the blend-file.

#### Unpack Into Files

Unpack all files packed into this blend-file to external ones.

#### Make All Paths Relative

Make all paths to external files [Relative Paths](https://docs.blender.org/manual/en/latest/files/blend/open_save.html#files-blend-relative-paths) to current blend-file.

#### Make All Paths Absolute

Make all paths to external files absolute (= full path from the system’s root).

#### Report Missing Files

This option is useful to check if there are links to unpacked files that no longer exist. After selecting this option, a warning message will appear in the Info editor’s header. If no warning is shown, there are no missing external files.

#### Find Missing Files

In case you have broken links in a blend-file, this can help you to fix the problem. A File Browser will show up. Select the desired directory (or a file within that directory), and a search will be performed in it, recursively in all contained directories. Every missing file found in the search will be recovered. Those recoveries will be done as absolute paths, so if you want to have relative paths you will need to select _Make All Paths Relative_. 

### Clean Up

#### Unused Data-Blocks

Remove unused data-blocks from both the current blend-file and any [Linked Data](https://docs.blender.org/manual/en/latest/files/linked_libraries/link_append.html) (cannot be undone). See the [Outliner](https://docs.blender.org/manual/en/latest/editors/outliner/interface.html#bpy-ops-outliner-orphans-purge) for more information.

#### Recursive Unused Data-Blocks

Remove all unused data-blocks from both the current blend-file and any [Linked Data](https://docs.blender.org/manual/en/latest/files/linked_libraries/link_append.html) including any indirectly used data-blocks i.e. those only used by unused data-blocks.

#### Unused Linked Data-Blocks

Remove unused data-blocks from only [Linked Data](https://docs.blender.org/manual/en/latest/files/linked_libraries/link_append.html).

#### Recursive Unused Linked Data-Blocks

Remove all unused data-blocks from only [Linked Data](https://docs.blender.org/manual/en/latest/files/linked_libraries/link_append.html) including any indirectly used data-blocks i.e. those only used by unused data-blocks.

#### Unused Local Data-Blocks

Remove all unused data-blocks from only the current blend-file.

#### Recursive Unused Local Data-Blocks

Remove all unused data-blocks from only the current blend-file including any indirectly used data-blocks i.e. those only used by unused data-blocks.