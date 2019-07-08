In the zipped part of the file, another format of tags are used in various places:

    EPBBlockTag<T>
    {
        EPBBlockTagType type;
        EPBString name;
        T         value;
    }

where T correspond to the names of the following enum:

    enum EPBBlockTagType : UInt8
    {
        UInt32            = 0,
        EPBString         = 1,
        bool              = 2,
        float             = 3,
        EPBBlockTagColour = 5
    }

    EPBBlockTagColour
    {
        UInt8 alpha;
        UInt8 red;
        UInt8 green;
        UInt8 blue;
    }

# Uses and special cases
In EPBBlockTags of type UInt32 and name="Pos", the value is to be interpreted as an EPBBlockPos.

## Blocktags section
<table>
 <tr><th colspan="3">Unknown (Pyramid-Instance-Portal.epb)</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>PF</td>    <td>EPBString</td><td>Seen value: "Instance"</td></tr>
 <tr><td>Entity</td><td>EPBString</td><td>Seen value: "Pyramid Madness"</td></tr>

 <tr><th colspan="3">Unknown (BAF_XenuMainframe.epb)</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>PF</td>    <td>EPBString</td><td>Seen value: ""</td></tr>
 <tr><td>Entity</td><td>EPBString</td><td>Seen value: "RST@Radar Station"</td></tr>
 <tr><td>Origin</td><td>UInt32</td>   <td>Seen value: 255</td></tr>

 <tr><th colspan="3">Spawner (BAO_AntarisSpacefarm.epb)</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>Cnt</td> <td>UInt32</td>   <td>Number of entities to spawn</td>  </tr>
 <tr><td>Ents</td><td>EPBString</td><td>Comma-separated list of entities to spawn. Maps to Entity.Name in "Configuration/Config_Example.ecf".</td>  </tr>
 <tr><td>Pos</td> <td>EPBString</td><td>Seems to be a list of six integers separated by comma. Seen value: "15,15,5,1,15,15"</td></tr>

 <tr><th colspan="3">Unknown (Prefabs/BAF_Unknown-Armed.epb)</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>sizeFr</td> <td>UInt32</td><td>Seen value: 8</td></tr>
 <tr><td>sizeS1p</td><td>UInt32</td><td>Seen value: 6</td></tr>
 <tr><td>sizeS1n</td><td>UInt32</td><td>Seen value: 2</td></tr>
 <tr><td>sizeS2p</td><td>UInt32</td><td>Seen value: 2</td></tr>
 <tr><td>sizeS2n</td><td>UInt32</td><td>Seen value: 6</td></tr>

 <tr><th colspan="3">Display (Prefabs/BA_CivilExcavationSite.epb)</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>Text</td><td>EPBString</td>        <td>UTF8 text, may contain multiple lines. Seen value: "CANTINA"</td></tr>
 <tr><td>ColF</td><td>EPBBlockTagColour</td><td>Foreground colour. Seen value: (90, 135, 187, 255)</td></tr>
 <tr><td>ColB</td><td>EPBBlockTagColour</td><td>Background colour. Seen value: (0, 0, 0, 0)</td></tr>
 <tr><td>FS</td>  <td>UInt32</td>           <td>Font size. Seen value: 13</td></tr>

 <tr><th colspan="3">Unknown (BAF_XenuMainframe.epb)</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>AttM</td><td>UInt32</td><td>Seen value: 247</td></tr>
 <tr><td>AttT</td><td>UInt32</td><td>Seen value: 255</td></tr>
 <tr><td>AttA</td><td>UInt32</td><td>Seen value: 255</td></tr>

 <tr><th colspan="3">Spotlight (BAJ_SmugglerBarge_Br1_T1.epb)</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>Intens</td>   <td>float</td>            <td>Intensity. Seen value: 1.0</td></tr>
 <tr><td>Range</td>    <td>float</td>            <td>Range. Seen value: 5.0</td></tr>
 <tr><td>Col</td>      <td>EPBBlockTagColour</td><td>Colour. Seen value: (255, 255, 255, 255)</td></tr>
 <tr><td>BInt</td>     <td>float</td>            <td>Seen value: 0.0</td></tr>
 <tr><td>BLen</td>     <td>float</td>            <td>Seen value: 0.5</td></tr>
 <tr><td>BOffs</td>    <td>float</td>            <td>Seen value: 0.0</td></tr>
 <tr><td>Spot</td>     <td>bool</td>             <td>Seen value: false</td></tr>
 <tr><td>SpotAngle</td><td>float</td>            <td>Angle in degrees. Seen value: 90.0</td></tr>

 <tr><th colspan="3">Vendor (BA_CherryCakeClub.epb)</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>Ent</td>    <td>EPBString</td><td>Name of the trader entity. Seen value: "Trader1"</td></tr>
 <tr><td>Type</td>   <td>EPBString</td><td>Maps to a "Trader" specification using "Name" in "Content/Configuration/TraderNPCConfig.ecf". Seen value: "PaxPurgatory"</td></tr>
 <tr><td>Pay</td>    <td>UInt32</td>   <td>Seen value: 255</td></tr>
 <tr><td>Restock</td><td>UInt32</td>   <td>Time between restocks. TODO: What is the unit? Seen value: 60</td></tr>

 <tr><th colspan="3">Constructor (PrefabsStock/CV_Prefab_Tier2c)</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>HaveIN</td>    <td>EPBBool</td><td>Specifies that this device needs to be connected to logistics system</td></tr>
 <tr><td>HaveOUT</td>   <td>EPBBool</td><td>Specifies that this device needs to be connected to logistics system</td></tr>

 <tr><th colspan="3">ContainerSpecialEvent</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>Items</td>    <td>EPBString</td><td>Comma separated list of items stored in the box. Each item is represented by "itemId:u0:u1:count:u2" where itemId matches Item Id in Config.ecf, count is the number of items in the stack and u0, u1 and u2 are currently unknown. For a multitool t2 u0 has been seen to be 230, could this be the fuel/ammo amount? One of the other unknowns is probably damage state.</td></tr>
</table>

## SignalSources section
<table>
 <tr><th colspan="3">Prefabs/BAF_Unknown-Armed.epb</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>Name</td>    <td>EPBString</td><td>Name of the signal. Seen value: "Engine-View"</td></tr>
 <tr><td>Pos</td><td>UInt32</td><td>EPBBlockPos of the source. Seen value: (21, 13, 23) u1=0x08 u2=0x08</td></tr>
 <tr><td>State</td><td>UInt32</td><td>Initial state. Seen value: 0x00020000</td></tr>
</table>

## SignalTargetMappings section
<table>
 <tr><th colspan="3">Prefabs/BAF_Unknown-Armed.epb</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>Pos</td> <td>UInt32</td><td>EPBBlockPos of the target block that follows this signal. Seen value: (36, 0, 38) u1=0x08 u2=0x08</td></tr>
 <tr><td>Func</td><td>UInt32</td><td>Function. Seen value: 3</td></tr>
 <tr><td>Beh</td> <td>UInt32</td><td>Behaviour. Seen value: 1</td></tr>
 <tr><td>Inv</td> <td>bool</td>  <td>Inverted. Seen value: True</td></tr>
</table>

## SignalOperators section
<table>
 <tr><th colspan="3">Prefabs/BAF_Unknown-Armed.epb</th></tr>
 <tr><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>OpName</td><td>EPBString</td><td>Seen value: "titleCircuit4xOr"</td></tr>
 <tr><td>OutSig</td><td>EPBString</td><td>Name of the output signal. Seen value: "Sig001"</td></tr>
 <tr><td>InSig0</td><td>EPBString</td><td>Name of input signal 0. Seen value: "O2-Storage-A"</td></tr>
 <tr><td>InSig1</td><td>EPBString</td><td>Name of input signal 1. Seen value: "O2-Storage-B"</td></tr>
 <tr><td>InSig2</td><td>EPBString</td><td>Name of input signal 2. Seen value: "O2-Storage-C"</td></tr>
 <tr><td>InSig3</td><td>EPBString</td><td>Name of input signal 3. Seen value: "O2-Storage-D"</td></tr>
 <tr><td>FPar</td><td>float</td>      <td>Seen value: 1.0</td></tr>
</table>