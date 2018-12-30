The Empyrion Blueprint format is used to save blueprints of models in the game.

The files of this format comprise two parts, one for quick and immediate access and one zipped part that defies detais suck as blocks, colours, textures and signal logic.

The structure is somewhat close to this:

    EPB
    {
        UInt32       version;
        byte         bluePrintType; //0 = Voxel, 2 = Base, 4 = SmallVessel, 8 = CapitalVessel, 16 = HoverVessel
        UInt32       width;
        UInt32       height;
        UInt32       depth;
        UInt16       unknown01;

        UInt16       nMetaTags;
        EPBMetaTag[] tags;

        UInt16       unknown02;

        UInt32       nLights;
        UInt32       unknownCount01;
        UInt32       nDevices;
        UInt32       unknownCount02;
        UInt32       nBlocks;
        #if version >= 14
        UInt32       unknownCount03;
        #endif
        #if version >= 18
        UInt32       nTriangles;
        #endif

        #if version > 12
        UInt16                     nBlockCounts;
        EPBBlockCount[nBlockCount] blockCounts;
        #endif

        byte         unknown05;

        UInt16       nDeviceGroups;
        EPBDeviceGroup[nDeviceGroups] deviceGroups;

        byte[rest]   zippedData; // PKZipped block, In versions < 22, replace the two zero bytes before 0x03, 0x04, ... with 'PK' (0x50, 0x4b) before unzipping
    }
    EPBString
    {
        byte[] len; // As long as top bit is set, interpret the next byte as part of the length indicator - shift and add.
        byte[] utf8Characters; // len number of bytes worth of UTF8 character data
    }
    EPBBlockCount
    {
        UInt16 blockType;
        UInt32 count;     // Total number of blocks of this type in the blueprint
    }
    EPBDeviceGroup
    {
        EPBString name;
        #if Version >= 20
        UInt8     deviceGroupUnknown03; // Some v20 files still omit this. It is unclear how these can be read by the game
        #endif
        UInt8     deviceGroupUnknown01;
        UInt8     shortcut; // Index of the custom switch in the main control panel or 0xff for "none"
        UInt16    nDevices;
        EPBDeviceGroupEntry[nDevices] entries;
    }
    EPBDeviceGroupEntry
    {
        EPBBlockPos pos;
        EPBString name;
    }
    EPBBlockPos
    {
        UInt32 u1     : 4, // uuuu---- -------- -------- --------
               x      : 8, // ----xxxx xxxx---- -------- --------
               y      : 8, // -------- ----yyyy yyyy---- --------
               u2     : 4, // -------- -------- ----uuuu --------
               z      : 8; // -------- -------- -------- zzzzzzzz
    }

To see the details of the model, the zippedData block must be unzipped by replacing the two zero bytes before 0x03, 0x04 with 'PK' (0x50, 0x4b) and running the PK unzip algorithm on the rest of the file. The resulting structure is close to something like this:

    EPBBlocks
    {
        EPBMatrix<EPBBlock> blocks;
        EPBMatrix<EPBDamageState> damageStateMatrix;
        byte nUnknown02; // If 0, replace with width * height * depth
        byte[nUnknown02] unknown02;
        EPBMatrix<EPBColour> colours;
        EPBMatrix<EPBTexture> textures;
        #if version >= 20
        EPBMatrix<EPBTextureFlip> textureFlips;
        #endif
        EPBMatrix<EPBSymbol> symbols;
        #if version >= 20
        EPBMatrix<EPBSymbolRotation> symbolRotations;
        #endif
        UInt16 nUnknown06;
        EPBUnknown06[nUnknown06] unknown06;
        UInt16 unknown07;
        UInt16 nSignals;
        EPBSignal[nSignals] signals;
        #if version >= 20
        UInt16 nLogic;
        EPBLogic[nLogic] logics;
        #endif
        byte unknown08;
        UInt16 nLogicOps;
        EPBLogicOp[nLogicOps] logicOps;
        byte[rest] unknown;
    }
    EPBMatrix<T>
    {
        UInt32 matrixSize; // width * height * depth / 8
        byte[matrixSize] matrix; //One bit per possible position in the voxel space, if true the data for this position follows
        T[x] data; // x = the total number of bits set to 1 in the matrix
    }
    EPBMatrix<EPBBlock>
    {
        UInt32 matrixSize;
        byte[matrixSize] matrix;
        EPBBlock[x] blocks;
    }
    EPBBlock
    {
        UInt32 data; // Bit mask: xxvvvvvu uuuuuuuu rrrrrbbb bbbbbbbb x and u = unknown, v = variant, r = rotation code, b = block type (This is not entirely correct)
    }
    EPBMatrix<EPBDamageState>
    {
        UInt32 matrixSize;
        byte[matrixSize] matrix;
        EPBDamageState[x] damageState;
    }
    EPBDamageState
    {
        UInt16 damage; // Number of hit points removed from the "fully healed state" of the corresponding block type
    }
    EPBMatrix<EPBColour>
    {
        UInt32 matrixSize;
        byte[matrixSize] matrix;
        EPBColour[x] colours;
    }
    EPBColour
    {
        UInt32 data; // Five bit colour indices for six sides, padded with zero
    }
    EPBMatrix<EPBTexture>
    {
        UInt32 matrixSize;
        byte[matrixSize] matrix;
        EPBTexture[x] textures;
    }
    EPBTexture
    {
        UInt64 data; // Six bit texture indices for six sides, padded with zero
    }
    EPBMatrix<EPBTextureFlip>
    {
        UInt32 matrixSize;
        byte[matrixSize] matrix;
        EPBTextureFlip[x] textureFlips;
    }
    EPBTextureFlip
    {
        byte data; // One bit for six sides, padded with zero. If 1, the texture is flipped.
    }
    EPBMatrix<EPBSymbol>
    {
        UInt32 matrixSize;
        byte[matrixSize] matrix;
        EPBSymbol[x] symbols;
    }
    EPBSymbol
    {
        UInt32 data; // Five bit symbol indices for six sides and a two bit symbol page index
    }
    EPBMatrix<EPBSymbolRotation>
    {
        UInt32 matrixSize;
        byte[matrixSize] matrix;
        EPBSymbolRotation[x] symbolRotations;
    }
    EPBSymbolRotation
    {
        UInt32 data; // Two bit symbol rotation codes for six sides, padded with zero
    }
    EPBUnknown06
    {
        byte[5] unknown06a;
        UInt16 nTags;
        EPBMetaTag[nTags] tags;
    }
    EPBSignal
    {
        byte unknown;
        UInt16 nTags;
        EPBMetaTag[nTags] tags;
    }
    EPBLogic
    {
        #if not first
        byte unknown01;
        #endif
        EPBString name;
        UInt16 nRules;
        byte unknown02;
        byte nTagsFirst;
        EPBLogicRule[nRules] rules(nTagsFirst);
    }
    EPBLogicRule(nTags)
    {
        byte unknown01;
        #if not first
        byte unknown02;
        UInt16 nTags;
        #endif
        EPBMetaTag[nTags] tags;
    }
    EPBLogicOp
    {
        byte unknown01;
        UInt16 nTags;
        EPBMetaTag[nTags] tags;
    }
