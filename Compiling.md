Compiling the Halo 2 HD patch requires the following tools to perform:
- [XboxImageXploder](https://github.com/grimdoomer/XboxImageXploder)
- [XePatcher v2.9](http://icode4.coffee/files/XePatcher_2.9.zip)

## Step 1: Expanding the xbe file
The first step is to create a new code segment in the clean Halo 2 xbe file. This can be done with XboxImageXploder using the following command:

`
XboxImageXploder.exe <xbe file> .hacks 8192
`

The HD patch is expecting the .hacks code segment address and offset to match the following values. If the values output by XboxImageXploder don't match the values below you'll need to update the HacksSegmentAddress and HacksSegmentOffset values in the patch assembly file. \
```
%define ExecutableBaseAddress           00010000h           ; Base address of the executable
%define HacksSegmentAddress             00586000h           ; Virtual address of the .hacks segment
%define HacksSegmentOffset              004a3000h           ; File offset of the .hacks segment
%define HacksSegmentSize                00002000h           ; Size of the .hacks segment
```

## Step 2: Compiling and applying the patch
Next the patch file can be compiled using XePatcher and applied to the expanded xbe file. You'll need XePatcher 2.9 or newer, older versions will not work. The patch file can be compiled and applied using the following command:

`
XePatcher.exe" -p <halo2_hd_patches.asm> -proc x86 -bin <expanded xbe file> -o <output xbe file>
`

Where `<halo2_hd_patches.asm>` is the full file path to the halo2_hd_patches.asm file, `<expanded xbe file>` is the xbe file produce in step 1, and `<output xbe file>` is the file path of the patched xbe that will be output. The output xbe file path must be different from the expanded xbe file path. If any errors occurred during compilation they will be printed out and must be fixed. If no errors are printed then the patch was compiled and applied successfully.