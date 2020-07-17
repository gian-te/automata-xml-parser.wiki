Welcome to the automata-xml-parser wiki!

Given an XML file, determine whether the syntax is correct or not. See the project specifications for more specific details.

Limitations:

tags and attribute names must contain letters, numbers, and underscores only. Do NOT support :, -, and . for this problem.
Files must begin with a header at the minimum. You do not need to check if the attributes of the header are correct. Focus on syntax not semantics, except for the header tag containing the identifier "xml".


**Input Format**

Input consists of a source code file.

**Constraints**

Size of the file is at most 100 KB.

**Output Format**

If the file follows the XML syntax as described in the specifications document with the above limitations, print "YES" (without quotes) on a line by itself.

Otherwise, print "NO" (without quotes) on a line by itself.


**Sample Input 0**

`<?xml version="1.0" encoding="UTF-8" ?>
<XMLFile>
    <Colors>
        <Color1>White</Color1>
        <Color2>Blue</Color2>
        <Color3>Black</Color3>
        <Color4 Special="Light\tOpaque">Green</Color4>
        <Color5>Red</Color5>
    </Colors>
    <Fruits>
        <Fruits1>Apple</Fruits1>
        <Fruits2>Pineapple</Fruits2>
        <Fruits3>Grapes</Fruits3>
        <Fruits4>Melon</Fruits4>
    </Fruits>
</XMLFile>`

**Sample Output 0**

`YES`


**Sample Input 1**

`<?xml version="1.0" encoding="UTF-8"?>
<WindowElement xmins="http://windiws.lbl.gov" xsi="http://www.w3.org/2001/XMLSchema-instance" schemaLocation="http://windows.lbl.gov BSDG-v1.4xsd">
<Optical>
<Layer>
    <Material>
        <Name>Perfect Diffuser</Name>
        <Manufacturer>ACME Surfaces</Manufacturer>
        <Width unit="Meter">1.000</Width>
        <Height unit="Meter">1.000</Height>
    </Material>
    <DataDefinition>
        <IncidentDataStructure>TensorTree3</IncidentDataStructure>
    </DataDefinition>
    <WavelengthData>
        <LayerNumber>System</LayerNumber>
        <Wavelength unit="Integral">Visible</Wavelength>
        <SourceSpectrum>CIE Illuminant D65 1nm.ssp</SourceSpectrum>
        <DetectorSpectrum>ASTM E308 1931 Y.dsp</DetectorSpectrum>
        <WavelengthDataBlock>
            <WavelengthDataDirection>Reflection Back</WavelengthDataDirection>
            <AngleBasis>LBNL/Shirley-Chiu</AngleBasis>
            <ScatteringDataType>BRDF</ScatteringDataType>
            <ScatteringData>[ 0.318309886 ]</ScatteringData>
        </WavelengthDataBlock>
    </WavelengthData>
</Layer>
</Optical>
</WindowElement>`

**Sample Output 1**

`YES`


**Sample Input 2**

`<?xml version="1.0" encoding="utf-8" ?>
<cim-Substation rdf:ID="_28159176D77E2467">
    <cim-Naming.name>LEGAZZI</cim-Naming.name>
    <cim-Substation.MemberOf_SubControlArea rdf:resource="#_55D3DE" />
</cim-Substation>
<cim-EnergyConsumer rdf:ID="_294A4B69">
    <cim-EnergyConsumer.pfixed>19.78</cim-EnergyConsumer.pfixed>
    <cim-EnergyConsumer.qfixed>10.78</cim-EnergyConsumer.qfixed>
    <cim-EnergyConsumer.LoadArea rdf:resource="#_9C245B" />
    <cim-Naming.name>4117</cim-Naming.name>
</cim-EneergyConsumer>`

**Sample Output 2**

`NO`


Code may be compiled in a HackerRank challenge
[here](https://www.hackerrank.com/contests/theory-of-computation-machine-project/challenges/xml-parsing/problem)
