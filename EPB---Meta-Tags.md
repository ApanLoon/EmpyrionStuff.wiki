EPB files contain two sets of tag-value data. One, EPBMetaTag, is used in the main file for creation info and the other, EPBBlockTag, is used in spawner and logic definitions.

# EPBMetaTag
All EPBMetaTags consists of a key, a type and a value:

    EPBMetaTag
    {
        UInt32    key;
        UInt32    type; // 0 = string, 0x01000000 = Unknownx01, 0x02000000 = Unknownx02, 0x03000000 = Unknownx03, 0x04000000 = Unknownx04, 0x05000000 = Unknownx05
        EPBMetaValue value;
    }
    EPBMetaValue<string>
    {
        EPBString string;
    }
    EPBMetaValue<Unknown0x01>
    {
        UInt16 unknown;
    }
    EPBMetaValue<Unknown0x02>
    {
        byte[5] unknown;
    }
    EPBMetaValue<Unknown0x03>
    {
        byte[5] unknown;
    }
    EPBMetaValue<Unknown0x04>
    {
        byte[13] unknown;
    }
    EPBMetaValue<Unknown0x05>
    {
        byte[9] unknown; // This is a .Net/System.DateTime followed by a zero byte when used in the CreationTime key, other uses make less sense.
    }

## Known tags
    UnknownMetax01 = 0x01
    UnknownMetax03 = 0x03
    UnknownMetax04 = 0x04
    UnknownMetax05 = 0x05
    UnknownMetax06 = 0x06
    UnknownMetax07 = 0x07
    BuildVersion   = 0x08
    CreationTime   = 0x09
    CreatorName    = 0x0a
    CreatorId      = 0x0b // Shows up in the statistics tab in game
    OwnerName      = 0x0c
    OwnerId        = 0x0d
    UnknownMetax0E = 0x0e
    UnknownMetax0F = 0x0f
    UnknownMetax10 = 0x10
    UnknownMetax11 = 0x11
    UnknownMetax12 = 0x12

# EpbBlockTag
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

## Uses and special cases
In EPBBlockTags of type UInt32 and name="Pos", the value is to be interpreted as an EPBBlockPos.
<table>
 <tr><th colspan="4">Pyramid-Instance-Portal.epb</th></tr>
 <tr><th>Section</th><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>blockTags</td><td>PF</td>    <td>EPBString</td><td>Seen value: "Instance"</td></tr>
 <tr><td>blockTags</td><td>Entity</td><td>EPBString</td><td>Seen value: "Pyramid Madness"</td></tr>
 <tr><th colspan="4">Spawner (BAO_AntarisSpacefarm.epb)</th></tr>
 <tr><th>Section</th><th>Name</th><th>Type</th><th>Description</th></tr>
 <tr><td>blockTags</td><td>Cnt</td> <td>UInt32</td>   <td>Number of entities to spawn</td>  </tr>
 <tr><td>blockTags</td><td>Ents</td><td>EPBString</td><td>Name of the entity to spawn</td>  </tr>
 <tr><td>blockTags</td><td>Pos</td> <td>EPBString</td><td>Seems to be a list of six integers separated by comma. Seen value: "15,15,5,1,15,15"</td></tr>
</table>