**UNDER DEVELOPMENT**



The following table lists the accepted COSP versions for production of CMIP6 data. Older versions contain bugs that affect some some diagnostics or lack some capabilities, so we recommend to update to the latest version whenever possible.

<CENTER>
<TABLE CELLPADDING=3 BORDER="1">
<CAPTION><STRONG>COSP v1.x</STRONG></CAPTION>
<TR><TH ALIGN="CENTER"><B>VERSION</B></TH>
<TD ALIGN="CENTER"><B>ERRORS</B></TD>
<TD ALIGN="CENTER"><B>LIMITATIONS</B></TD>
<TD ALIGN="CENTER"><B>DIAGNOSTICS AFFECTED</B></TD>
<TD ALIGN="CENTER"><B>NOTES</B></TD>
</TR>
<TR><TD ALIGN="CENTER">v1.4.0</TD>
<TD ALIGN="LEFT">Error in treatment of mixed-phase clouds in MODIS simulator.</TD>
<TD ALIGN="CENTER">Unable to produce
diagnostics in CFMIP3 data
request:
<SUB>Optical_Thickness_vs_ReffICE*
Optical_Thickness_vs_ReffLIQ*</SUB></TD>
<TD ALIGN="CENTER">MODIS simulator (field within type cosp_modis):

<SUB>

Cloud_Fraction_Total_Mean

Cloud_Fraction_Water_Mean

Cloud_Fraction_Ice_Mean

Cloud_Fraction_High_Mean

Cloud_Fraction_Mid_Mean

Cloud_Fraction_Low_Mean

Optical_Thickness_Total_Mean

Optical_Thickness_Water_Mean

Optical_Thickness_Ice_Mean

Optical_Thickness_Total_LogMean

Optical_Thickness_Water_LogMean

Optical_Thickness_Ice_LogMean

Cloud_Particle_Size_Water_Mean

Cloud_Particle_Size_Ice_Mean

Cloud_Top_Pressure_Total_Mean

Liquid_Water_Path_Mean

Ice_Water_Path_Mean

Optical_Thickness_vs_Cloud_Top_Pressure*
</SUB>
NOTE: Most impacts are expected to affect
only column fields in which mixed-phase
clouds are visible from the top of the
atmosphere.</TD>
<TD ALIGN="CENTER">
<B>Option 1</B>: Submit to CMIP6/CFMIP3 with
affected diagnostics omitted.

<B>Option 2</B>: Update to COSPv1.4.2
The following [patch](https://github.com/CFMIP/COSPv1/blob/beta_v1.4.2/patch.v1.4.0_to_v1.4.2.tar) (~500 lines of code) can be applied directly to your COSPv1.4
source code to update it to v1.4.2.

Highlighted changes can be seen here:

For [v1.4.0 -> v1.4.1](https://github.com/CFMIP/COSPv1/commit/88a3582f5beb7cbcf0acd39bcb4d7be1833d83ee)

For [v1.4.1 -> v1.4.2](https://github.com/CFMIP/COSPv1/commit/d52a21240883b29fb309e9ddb77e4f661dc047d2)</TD>
</TR>

<TR><TD ALIGN="CENTER">v1.4.1</TD>
<TD ALIGN="LEFT">
 <LI> Error in treatment of mixed phase clouds in MODIS simulator.
 <LI> There are 2 issues with the new MODIS diagnostics: 1) reported as fractional values, should be in percent and 2) require initialization.</TD>
<TD ALIGN="CENTER">Limitations</TD>
<TD ALIGN="CENTER">
MODIS simulator (fields within type cosp_modis):

<SUB>

Cloud_Fraction_Total_Mean

Cloud_Fraction_Water_Mean

Cloud_Fraction_Ice_Mean

Cloud_Fraction_High_Mean

Cloud_Fraction_Mid_Mean

Cloud_Fraction_Low_Mean

Optical_Thickness_Total_Mean

Optical_Thickness_Water_Mean

Optical_Thickness_Ice_Mean

Optical_Thickness_Total_LogMean

Optical_Thickness_Water_LogMean

Optical_Thickness_Ice_LogMean

Cloud_Particle_Size_Water_Mean

Cloud_Particle_Size_Ice_Mean

Cloud_Top_Pressure_Total_Mean

Liquid_Water_Path_Mean

Ice_Water_Path_Mean

Optical_Thickness_vs_Cloud_Top_Pressure*

Optical_Thickness_vs_ReffICE*

Optical_Thickness_vs_ReffLIQ*
</SUB>
</TD>
<TD ALIGN="CENTER">
<B>Option 1:</B> Submit to CMIP6/CFMIP3 with
affected diagnostics omitted.

<B>Option 2:</B> Update to COSPv1.4.2.

The following [patch](https://github.com/CFMIP/COSPv1/blob/beta_v1.4.2/patch.v1.4.1_to_v1.4.2.tar) (18 lines of code) can be applied directly to your COSPv1.4.1 source code to update it to v1.4.2.

Highlighted changes can be seen [here](https://github.com/CFMIP/COSPv1/commit/d52a21240883b29fb309e9ddb77e4f661dc047d2).
</TD>

<TR><TD ALIGN="CENTER">v1.4.2</TD>
<TD ALIGN="LEFT">Potential divide-by-zero in MODIS and CALIPSO simulators.</TD>
<TD ALIGN="CENTER"></TD>
<TD ALIGN="CENTER">See details in the [pull request](https://github.com/CFMIP/COSPv1/pull/4) that fixes this bug.</TD>
<TD ALIGN="CENTER">CMIP6 diagnostics not affected.</TD>
</TR>
<TR><TD ALIGN="CENTER">v1.4.3</TD>
<TD ALIGN="LEFT">Not known.</TD>
<TD ALIGN="CENTER"></TD>
<TD ALIGN="CENTER"></TD>
<TD ALIGN="CENTER">No action needed.</TD>
</TR>
</TABLE>
<TABLE CELLPADDING=3 BORDER="1">
<CAPTION><STRONG>COSP v2.x</STRONG></CAPTION>
<TR><TH ALIGN="CENTER"><B>VERSION</B></TH>
<TD ALIGN="CENTER"><B>ERRORS</B></TD>
<TD ALIGN="CENTER"><B>LIMITATIONS</B></TD>
<TD ALIGN="CENTER"><B>DIAGNOSTICS AFFECTED</B></TD>
<TD ALIGN="CENTER"><B>NOTES</B></TD>
</TR>
<TR><TD ALIGN="CENTER">v2.0</TD>
<TD ALIGN="LEFT">Error in treatment of mixed-phase clouds in MODIS simulator.</TD>
<TD ALIGN="CENTER">Limitations</TD>
<TD ALIGN="CENTER">
MODIS simulator (fields within type
cosp_outputs):

<SUB>

Cloud_Fraction_Total_Mean

Cloud_Fraction_Water_Mean

Cloud_Fraction_Ice_Mean

Cloud_Fraction_High_Mean

Cloud_Fraction_Mid_Mean

Cloud_Fraction_Low_Mean

Optical_Thickness_Total_Mean

Optical_Thickness_Water_Mean

Optical_Thickness_Ice_Mean

Optical_Thickness_Total_LogMean

Optical_Thickness_Water_LogMean

Optical_Thickness_Ice_LogMean

Cloud_Particle_Size_Water_Mean

Cloud_Particle_Size_Ice_Mean

Cloud_Top_Pressure_Total_Mean

Liquid_Water_Path_Mean

Ice_Water_Path_Mean

Optical_Thickness_vs_Cloud_Top_Pressure*

Optical_Thickness_vs_ReffICE*

Optical_Thickness_vs_ReffLIQ*
</SUB>
</TD>
<TD ALIGN="CENTER">
<B>Option 1:</B> Submit to CMIP6/CFMIP3 with
affected diagnostics omitted.

<B>Option 2:</B> Update to COSPv2.0.1.
This can be done by updating your local
COSP repository with the master (e.g. git
pull origin master). This change only
impacts a few lines of code.
Highlighted changes can be seen [here](https://github.com/CFMIP/COSPv2.0/commit/74cde20c63ad9a77f69ee329bb25cfb3bfb0ba0e).
</TD>
</TR>
<TR><TD ALIGN="CENTER">v2.0.1</TD>
<TD ALIGN="LEFT">Not known.</TD>
<TD ALIGN="CENTER"></TD>
<TD ALIGN="CENTER"></TD>
<TD ALIGN="CENTER"></TD>
</TR>
<TR><TD ALIGN="CENTER">v2.1</TD>
<TD ALIGN="LEFT">Not known.</TD>
<TD ALIGN="CENTER"></TD>
<TD ALIGN="CENTER"></TD>
<TD ALIGN="CENTER"></TD>
</TR>
</TABLE>
</CENTER>

