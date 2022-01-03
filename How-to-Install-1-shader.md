Let's say you just need 1 of the shader materials named `test_1234`, this is how you compile and use it:

- Be sure that you have [Modtools](https://github.com/promod/CoD4-Mod-Tools) properly installed.
- Copy and Paste `deffiles/materials/z_test_1234.template`<br>
    [![ss](https://drive.google.com/uc?export=view&id=1930zvjGgMrxK_4n1MR-H84otJpyYAjYx)](https://drive.google.com/file/d/1930zvjGgMrxK_4n1MR-H84otJpyYAjYx/view)
- Copy and Paste `2d-mats.gdt` to `cod4/source_data/` (recommended)
- Open `cod4/source_data/2d-mats.gdt`
- Select `test_1234` from left pane<br>
    [![ss](https://drive.google.com/uc?export=view&id=1Q3cuPpOS7ZAAXE_fcpHPEEpCEseExj18)](https://drive.google.com/file/d/1Q3cuPpOS7ZAAXE_fcpHPEEpCEseExj18/view)
- Hit <kbd>F10</kbd> to compile and create materials
- Check if `raw/materials/test_1234` exists

### ⚠️ Just having the materials won't work. You need to have required files in folders `statemaps, techsets, techsets/sm2, techniques` and must compile .hlsl file pair in `raw/shader_bin/shader_src`

- Copy and Paste `raw/statemaps/default2d_alpha.sm`
- Copy and Paste `raw/techsets/hud_test_1234.techset` and `raw/techsets/sm2/hud_test_1234.techset`
- Copy and Paste `raw/techniques/tech_test_1234.tech`
- Copy and Paste `raw/shader_bin/shader_src/ps_3_0_2d_test_1234.hlsl` and `raw/shader_bin/shader_src/vs_3_0_2d_test_1234.hlsl`

Now compile .hlsl file pairs

- Go to `raw/shader_bin/`
- Create a folder named `backups` (or else you'll need to run shader_tool in administrator mode)
- Click on address bar
- Type `cmd` and press <kbd>Enter</kbd><br>
    [![ss](https://drive.google.com/uc?export=view&id=1rFC3sRYqa0Kly2lo0cgQHTebR-o1IZGK)](https://drive.google.com/file/d/1rFC3sRYqa0Kly2lo0cgQHTebR-o1IZGK/view)
- Type `shader_tool 2d_test_1234` and hit <kbd>Enter</kbd>
- It should show something like this:<br>
    [![ss](https://drive.google.com/uc?export=view&id=1ZwqG8wFJVbjsId-Mz_n0YjQUF6b1dCAY)](https://drive.google.com/file/d/1ZwqG8wFJVbjsId-Mz_n0YjQUF6b1dCAY/view)

Now you can compile your mod/map and compilation should be successful.
If it's unsuccessful, check if you have pasted files correctly.



>Test it in-game:

in .csv: `material,test_1234`

```
itemDef
{
    rect			50 0 200 200 HORIZONTAL_ALIGN_CENTER VERTICAL_ALIGN_CENTER
    style			WINDOW_STYLE_SHADER
    forecolor		1 1 1 1
    background		"test_1234"
    border			1
    bordercolor		0.5 0.5 0.5 0.5
    visible			1
}
```
Should look exactly like this:<br>

[![test_1234](https://drive.google.com/uc?export=view&id=1kJ8st7wUWRSUwloJh5OdkGnpVFv7bLzp)](https://drive.google.com/file/d/1kJ8st7wUWRSUwloJh5OdkGnpVFv7bLzp/view)

Don't forget to ⭐ the repo if it helped 😄
