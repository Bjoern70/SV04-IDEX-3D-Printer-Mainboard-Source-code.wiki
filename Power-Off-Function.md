The firmware supports g-code instruction M81 "Suicide", that shut the printer down and cuts the power connection.
The Power Off Button in the extra settings menu triggers that function.
> [!NOTE]
> The stock SV04 will not be able to shut down without extra hardware.
> A low cost approach can be found here: 
> https://github.com/Bjoern70/SV04-SuicideSwitch

Technically, the M81 instruction changes pin PE4 on the motherboard connector J2 from high to low. For more information, see the SV04 SuicideSwitch repository above.