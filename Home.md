### **Welcome to the Minetweaker-Gregtech-5-Addon wiki!**

The following machines and methods are available with Gregtech 5 Addon Mod 0.5.0: 
https://www.dropbox.com/s/emtbjv6fq8feoqr/gttweaker-1.7.10-0.5.0.jar?dl=0


> import mods.gregtech.AssemblerLiq; (Lquid Support for the Assembler)
> import mods.gregtech.Autoclave;
> import.mods.gregtech.BlastFurnaceLiq;
> import mods.gregtech.Brewery;
> import mods.gregtech.CentrifugeLiq; (Liquid and EU Support for the Centrifuge)
> import mods.gregtech.ChemicalBathLiq;
> import.mods.gregtech.ChemicalReactorLiq; (Liquid Support for the Chemical Reactor)
> import mods.gregtech.Distillery;
> import mods.gregtech.Fermenter;
> import mods.gregtech.FluidExtractor;
> import mods.gregtech.FluidSolidifier;
> import mods.gregtech.FormingPress;
> import mods.gregtech.Mixer;
> import mods.gregtech.PrecisionLaser;
> import mods.gregtech.Printer;
> import mods.gregtech.Pulverizer;
> import mods.gregtech.SawLiq; (Liquid Support for the Cutting Saw)
> import mods.gregtech.Sifter;



AssemblerLiq.addRecipe(output, input1, input2, liquid, durationTicks, euPerTick);
Autoclave.addRecipe(output, input, liquid, chance, durationTicks, euPerTick);   (chance 9000 = 90%)
BlastFurnaceLiq.addRecipe(output1, output2, liquidInput, liquidOutput, durationTicks, euperTick, heat);  heat= max 3600 K (3600) Fluid output can be null because there is no output
Brewery.addRecipe(liquidOutput, liquidInput, true or false); (true = Recipe are hidden)
CentrifugeLiq.addRecipe(output1, output 2, output3, output4, output5, output6, liquidInput, input, cells, liquidOtput, chance1, chance2, chance3, chance4, chance5, chance6, durationTicks, euPerTick);  
(chance1 for output1...)
ChemicalBathLiq.addRecipe(outpu1, output2, output3, input, liquidInput, chance1, chance2, chance3, durationTicks, euPerTick);
ChemicalReactorLiq.addRecipe(output, liquidOutput, input, liquidInput, durationTicks, euPerTick);
Distillery.addRecipe(output, circuit, input,durationTicks, euPerTick, true or false); (false= Recipe are visible)
Fermenter.addRecipe(output, input,  durationTicks, true or false); (true = Recipe are hidden)
FluidExtractor.addRecipe(output, input, liquidOutput, outputChance, durationTicks, euPerTick); (5000 = 50% outputChance)
FluidSolidifier.addRecipe(output, mold, liquidInput, durationTick, euPerTick);
FormingPress.addRecipe(output, input1, input2, durationTicks, euPerTick);
PrecisionLaser.addRecipe(output, lense, input, durationTicks, euPerTick);
Mixer.addRecipe(output, liquidOutput, input1, input2, input3, input4, liquidInput, durationTicks, euPerTick);
Printer.addRecipe(output, input, DataStick, liquidInput, durationTicks, euPerTick);
Pulverizer.addRecipe([output, output2, output3, output4], input, [chance1, chance2, chance3, chance4], durationTicks, euPerTick);
SawLiq.addRecipe(output1, output2, input, liquidInput, durationTicks, euPerTick);
Sifter.addRecipe([output1, output2, otput3, output4, output5, output6, output7, output8, output9], input, 
[chance1, chance2, chance3, chance4, chance5, chance6, chance7, chance8, chance9], durationTicks, euPerTick);



