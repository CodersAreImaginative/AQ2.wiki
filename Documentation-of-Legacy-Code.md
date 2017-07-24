The below code is copied from the legacy AQ code:

`Type`
     `XYMapArray   = Array [1..320, 1..200] Of Byte;`
     `MapArray     = Array [1..64000] Of Byte;`
     `BitMapArray  = Array [1..16, 1..16] Of Byte;`
     `PBitMapArray = ^BitMapArray;`
     AreaRec      = Record
                      x1, y1,
                      x2, y2     : Word;

                      B          : Array [1..64000] Of Byte;
                    End;
     Writer       = Object
                      Body       : Array [0..255, 1..4, 1..5] Of Byte;

                      PenColour  : Byte;
                      BkGColour  : Byte;

                      Constructor Init(fn : String);

Load proportional font into "Body". Initialise PenColour and BkGColour

                      Procedure PtShadowWrite(x, y : Word; y1, y2 : Byte; S : String);  
                      Procedure PtShadowPlot(x, y : Word; y1, y2 : Byte; c : Char);

Write (y1, y2) part of font - usable for vertical scrolling

                      Procedure WkShadowWrite(x, y : Word; S: String);    
                      Procedure WkShadowPlot(x, y : Word; c : Char);

Depth / embossed writing with transparent background

                      Procedure ShadowWrite(x, y : Word; S: String); 
                      Procedure ShadowPlot(x, y : Word; c : Char);

Depth / embossed writing with enforced background color

                      Procedure SoftWrite(x, y : Word; S : String); 
                      Procedure SoftPlot(x, y : Word; c : Char);

Transparent background

                      Procedure HardWrite(x, y : Word; S : String);  
                      Procedure HardPlot(x, y : Word; c : Char);

Enforce background color

                    End;
     KnownManager = Object
                      KnownMapSizeInBytes       : Word;
                      CurrentMapId              : LongInt;

                      Width, Height             : Word;

                      kf                        : File;

                      KMap                      : Array [0..Pred(320*200 DIV 8)] Of Byte;

The known map uses 1 bit per map tile to record whether the tile has been discovered by the present civilization.

                      Constructor Init(W, H : Word);

Used in new games with W and H specifying the size of the map.

                      Constructor Load(Var src : File);

Used to load savegames with a handle passed to the file in question.

                      Procedure FlushKnownMap;

Presumably this is related to the paging that conserves space for the "known map".

                      Procedure LoadMap(id : LongInt);
                      Function AllocKnownMap : LongInt;
                      Function IsKnown(id : LongInt; x, y : Word) : Boolean;
                      Procedure ClearKnownMap(id : LongInt);
                      Procedure MakeKnown(id : LongInt; x, y : Word);
                      Procedure MakeKnownCircle(id : LongInt; x, y : Word);

MakeKnownCircle ensures that a number of tiles around an (x, y) coordinate pair is "discovered". Unfortunately, the civilisation to which it should be known seems to be implied.

                      Destructor Done;
                    End;
     ZMachine     = Object

The ZMachine is an attempt at saving a few kilobytes of memory by compressing city names to only use 4 instead of 8 bits per character. The added complexity saves roughly 4kb. This functionality will not be reproduced.

                      Tab      : String [15];
                      Tab2     : String [15];

                      c        : Word;

                      x_p      : Pointer;

                      ChunkPtr : Word;

                      LoNibble : Boolean;

                      ZChunk   : Array [1..8192] Of Byte;

                      Constructor Init;
                      Constructor Load(Var src : File);
                      Procedure x_init(p : Pointer);
                      Procedure xmit(b : Byte);
                      Function rexv : Byte;
                      Function ExpandStr(o : Word; len : Byte) : String;
                      Function PackStr(S : String) : Word;
                    End;
     PStrElement  = ^StringElement;
     StringElement= Record
                      Prev,
                      Next     : PStrElement;

                      S        : String [40];
                    End;
     StringLList  = Object
                      Work,
                      Head,
                      Tail     : PStrElement;

                      Elements : LongInt;

                      Constructor Init;
                      Procedure Add(St : String);
                      Function Get(N : LongInt) : String;
                      Procedure SetS(N : LongInt; St : String);
                      Destructor Done;
                    End;
     UnitManager  = Object
                      Block      : Array [1..MaxUnits DIV 6] Of Record
                                                                  UnitId  : Word;
                                                                  Data    : Array [1..3] Of Word;
                                                                End;

This class implements a form of paging thus reducing the storage required to keep track of units from 24kb to 4kb at the cost of added complexity and reduced performance. A re-design will keep everything in memory and have more emphasis on compartmentalisation and exposing a usable interface to other game components. Unused pages are stored in the temporary file "UNITINFO.($)", which is accessed through the umf filehandle.

                      MaxUsed    : Word;

                      CurrentBlId: LongInt;

                      umf        : File;

                      Constructor Init;
                      Constructor Load(Var src : File);
                      Constructor OldLoad(Var src : File);
                      Procedure FlushBlock;
                      Procedure LoadBlock(ui : LongInt);
                      Function AllocUnitBlock : LongInt;
                      Function Locate(ui : LongInt; uid : Word; o : Word) : Word;
                      Procedure ClearUnitInfo(ui : LongInt; uid : Word);
                      Function AddUnitInfo(ui : LongInt; uid : Word; ucode : Word; D1, D2, D3 : Word) : Word;
                      Destructor Done;
                    End;
     NoticeManager= Object
                      Notice     : Array [1..MaxUnits DIV 6] Of Record
                                                                  nid    : Byte;
                                                                  cptr   : Byte;
                                                                  Data   : Array [1..3] Of Word;
                                                                End;
                      MaxUsed    : Word;

                      CurrentId  : LongInt;

                      nmf        : File;

                      Constructor Init;
                      Constructor Load(Var src : File);
                      Procedure FlushN;
                      Procedure LoadN(ni : LongInt);
                      Function AllocN : LongInt;
                      Function AddNotice(ni : LongInt; id : Byte; cp : Byte; d1, d2, d3 : Word) : Word;
                      Procedure ClearN(ni : LongInt; o : Word);
                      Destructor Done;
                    End;
     MsgManager   = Object
                      AllocMap   : Array [1..MaxMessages] Of Byte;

                      ms         : String60;

                      mmf        : File;

                      Constructor Init;
                      Constructor Load(Var src : File);
                      Procedure Save(Var dst : File);
                      Function Store(St : String60) : Byte;
                      Function Get(No : Byte) : String60;
                      Procedure Clear(No : Byte);
                      Destructor Done;
                    End;
     ResTrans     = Object
                      OutR, InR       : Byte;

Indices to Input and Output resources.

                      ImpReq          : Word;

Index to the Improvement required to perform this resource transformation.

                      ProdReq         : Word;

Not sure what ProdReq refers to.

                      Ratio           : Byte;

Clearly the ratio between InR and OutR. Presumably number of InR to produce one unit of OutR.

                      Constructor Init(Var src : Text);

Loads the data from a textfile.

                    End;
     ResReq       = Object
                      Pr              : Byte;

Index to desired "production" (i.e. improvement or unit).

                      Re              : Byte;

Index to required resource type.

                      Amount          : Byte;

Amount of resources required.

                      Constructor Init(Var src : Text);
                    End;
     AdvReq       = Object
                      Pr              : Byte;

Index to desired "production" (i.e. improvement or unit).

                      Ad              : Word;

Index to required advance.

                      ScoreReq        : Word;

Some kind of score requirement? Not sure.

                      Constructor Init(Var src : Text);
                    End;
     Terrain      = Object
                      TCtype,
                      MoveCost,
                      DefenseBonus    : Byte;

                      ITR,
                      ActionCaps      : Byte;

ActionCaps should definitely be replaced by methods as object-internal logic should not be exposed.

                      { Coding of ActionCaps:
                          0-May Irrigate       <\
                          1-May build Roads    < \
                          2-May build Forts    < Settlers
                          3-May build Cities   </
                          4-Reserved
                          5-May perform acts of Diplomacy   <-  Emissaries
                          6-May carry Goods                 <-  Caravans
                          7-May carry Units                 <-  Ships
                      }

                      Name            : String [20];

                      ResourceYield   : Array [1..MaxRawResources] Of Byte;

                      Constructor Init(Var src : Text);
                    End;
     Improvement  = Object
                      Name       : String [20];
                      ProdReq    : Word;
                      ParentImp  : Byte;
                      Cost       : Word;

                      PicOffSet  : Word;
                      PicLength  : Byte;

                      Constructor Init(Var src : Text; Var picptr : Word);
                    End;
     SimpleTile   = Object
                      BitMap          : BitMapArray;

# Simpletile does not seem to be used directly but is instead "inherited" by city and (terrain)tile

                      Constructor Init(Var gfx : File);
                      Procedure Display(sx, sy : Word);
                    End;
     CityTile     = Object(SimpleTile)
                      Procedure Display(sx, sy : Word);
                    End;
     Tile         = Object(SimpleTile)
                      TerrainType     : Byte;

                      Constructor Init(Var src : Text; Var gfx : File);
                    End;
     GameUnit     = Object
                      X, Y       : Word;
                      Owner      : Byte;
                      MovesLeft  : ShortInt;
                      UType      : Byte;
                      SuppliesLeft
                                 : ShortInt;
                      Status     : Byte;

                      Constructor Init(nx, ny : Word; ut, o : Byte);
                      Constructor Load(Var src : File);
                    End;
     UnitType     = Object
                      Cost,
                      MaxMove,
                      Attack,
                      Defense,
                      Capacity   : Byte;

                      ImpReq     : Byte;

                      Name       : String [20];

                      ActionCaps : Byte;

                      TerrainCaps: Byte;

                      BitMap     : BitMapArray;

                      Constructor Init(Var src : Text; Var gfx : File);
                      Procedure Display(sx, sy : Word; r : Byte; ABitMap : PBitMapArray);
                    End;
     TilePtr      = ^Tile;
     TileArray    = Array [1..MaxTiles] Of Tile;
     CityTileArray= Array [1..MaxTiles] Of CityTile;
     TerrainPtr   = ^Terrain;
     GameUnitPtr  = ^GameUnit;
     CityPtr      = ^City;
     CityArray    = Array [1..MaxCities] Of CityPtr;
     UnitArray    = Array [1..MaxUnitTypes] Of UnitType;
     PKnownManager= ^KnownManager;
     PUnitManager = ^UnitManager;
     PNoticeManager
                  = ^NoticeManager;
     RoadArray    = Array [1..MaxRoads] Of BitMapArray;
     TileMap      = Object
                      Width,
                      Height     : Word;

                      Shadow,
                      Body       : ^MapArray;

                      Ti         : ^TileArray;

                      Ter        : Array [1..MaxTerrains] Of Terrain;

                      Constructor Init(lx, ly, rx, uy : Word; fn : String);
                      Constructor Load(Var src : File);
                      Procedure LoadTerrain(tfn : String);
                      Procedure LoadTiles(tfn, gfn : String);
                      Procedure LoadMap(lx, ly : Word; fn : String);
                      Procedure ShadowSet(x, y : Word; btp : Byte);
                      Procedure ShadowClear(x, y : Word; btp : Byte);
                      Function ShadowGet(x, y : Word) : Byte;
                      Function TiGet(x, y : Word) : TilePtr;
                      Function TerGet(x, y : Word) : TerrainPtr;
                      Function Get(x, y : Word) : Byte;
                      Procedure Put(x, y : Word; b : Byte);
                      Procedure Display(x, y, hx, hy : Word);
                      Function GetDefenseBonus(x, y : Word) : Word;
                      Destructor Done;
                    End;
     City         = Object
                      X, Y            : Word;
                      Owner           : Word;
                      NameIdx         : Word;
                      NameLen         : Byte;
                      Stores          : Array [1..MaxResources] Of Byte;
                      Population      : Word;
                      EthnicDist      : Array [1..MaxCivilizations] Of Byte;
                      Activity        : Word;
                      Progress        : Word;
                      Goal            : Word;
                      ResExp          : Byte;
                      Improv          : LongInt;
                      Surroundings    : Byte;

                      Constructor Init(nx, ny : Word; N : String; o, s : Byte);
                      Constructor Load(Var src : File);
                      Procedure AddEthnic(people : Byte; add : Integer);
                      Function Production : Word;
                      Function ResExpFields : Word;
                      Function Taxes : Word;
                      Function FoodReq : Word;
                    End;
     Civilization = Object
                      StartX,
                      StartY     : Word;

                      Control    : Byte;
                        { 0-Not Active   1-Local Human   2-Local Computer }

                      NamedCities,
                      BuiltCities: Word;

                      ResActivity: Word;

                      Knowledge  : Array [0..MaxAdvances] Of Word;

                      Population : LongInt;

                      ScienceCity: Integer;

                      Primitive  : Boolean;

                      Colour     : Byte;

                      Name       : String [20];

                      Wealth     : LongInt;

                      BlockId,
                      KnownId,
                      NoticeId   : LongInt;

                      NLP        : ShortInt;

                      CasteBonus : Array [1..MaxCastes] Of Byte;

                      CasteRank  : Array [1..MaxCastes] Of Byte;

                      Constructor Init(Var src : Text);
                      Constructor Load(Var src : File);
                      Procedure Ready(K : PKnownManager; UM : PUnitManager; N : PNoticeManager);
                    End;
     Advance      = Object
                      Name            : String [20];

                      MaxRes          : Word;

                      ResYear         : Integer;

                      Constructor Init(var src : Text);
                    End;
     AdvanceArray = Array [1..MaxAdvances] Of Advance;
     PAdvanceArray= ^AdvanceArray;
     Resource     = Object
                      Name            : String [20];

                      Constructor Init(Var src : Text);
                    End;`