Import new customer: STORES DISCOUNT
For new customer Stores discount 3 kinds of .csv files will come in.
xxxx-xx-xx-bateaux.csv
xxxx-xx-xx-velum.csv
xxxx-xx-xx-rideaux.csv

This files should be imported in new tables for Stores discount:

Table structure:


SD_ORDERS
intSDOrderid			int			id of the tables
intVadainOrderId  		int			int of  Vadainorder table
intStatusId 			int			statusid of the order
dtmImportdate 		datetime		date of import
dtmStatusdate 			datetime		date of status
intProdukttype			int
chvProduktname		varchar(50)		
chvTopdescription		varchar(50)
chvCustomername		varchar(30)
chvCustordernr  		varchar(20)
intCustorderline		int
chvBarcode	 		varchar(20)
chvClientname			varchar(30)
chvFabricarticlenr		varchar(20)
chvFabric			varchar(30)
chvFabricname			varchar(30)
chvFabricColor			varchar(30)
decFabricstrokes		decimal (9,2)
decFabricqty			decimal (9,2)
decFabricTotal			decimal (9,2)
chvLiningarticlenr		varchar(20)
chvLining			varchar(30)
chvLiningside			varchar(30)
decLiningstrokes		decimal (9,2)
decLiningqty			decimal (9,2)
decLiningTotal			decimal (9,2)
decHeight			decimal (9,2)
decWidth 			decimal (9,2)
decWidthFlat			decimal (9,2)
decCoefficient			varchar(30)
chvPiecePair			varchar(30)
decSegmentHeight		decimal (9,2)
numTunnels			numeric(4,0)
decLastsegment		decimal (9,2)
chvPerche			varchar(30)
decPercheqty			decimal (9,2)
chvFixation			varchar(30)
decFixationqty			decimal (9,2)
chvChaintype			varchar(30)
chvControlside 			varchar(30)
chvBottomkind			varchar(30)
chvRailColor 			varchar(30)
decRailsize 			decimal (9,2)
decOrderqty			decimal (9,2)
chvEmbrassetype		varchar(30)
chvEmbrasseqty		decimal (9,2)

SD_ARTICLES
intArticleid 			int
intProdukttype			int
chvArticlenr			varchar(30)
inyBNKH			tinyint
numMaxsizeBN			numeric (3,0)
inyMakingtypeId		int
inyLining			tinyint

SD_ARTICLESVADAIN
intArticleid 			int
intVadainArticleid		int
intPricetype			int

SD_LININGFABRICS
intSDLiningfabricsId		int
chvArticlenr			varchar(15)
chvLiningNormal		varchar(15)	
chvLiningDark			varchar(15)

 

SD_PRICEMATRIX
intFoldPriceId			int
intPricetype			int
decHeight			decimal(9,2)
decWidth40			decimal(9,2)
decWidth50			decimal(9,2)
decWidth60			decimal(9,2)
decWidth70			decimal(9,2)
decWidth80			decimal(9,2)
decWidth90			decimal(9,2)
decWidth100			decimal(9,2)
decWidth110			decimal(9,2)		
decWidth120			decimal(9,2)
decWidth130			decimal(9,2)		
decWidth140			decimal(9,2)
decWidth150			decimal(9,2)		
decWidth160			decimal(9,2)	
decWidth170			decimal(9,2)	
decWidth180			decimal(9,2)
decWidth190			decimal(9,2)		
decWidth200			decimal(9,2)
decWidth210			decimal(9,2)		
decWidth220			decimal(9,2)
decWidth230			decimal(9,2)	
decWidth240			decimal(9,2)	
decWidth250			decimal(9,2)	
decWidth260			decimal(9,2)	
decWidth270			decimal(9,2)	
decWidth280			decimal(9,2)	
decWidth290			decimal(9,2)	
decWidth300			decimal(9,2)	
decWidth310			decimal(9,2)	
decWidth320			decimal(9,2)	
decWidth330			decimal(9,2)	
decWidth340			decimal(9,2)	
decWidth350			decimal(9,2)	
dtmInsertdate			datetime


 

File content:

In case the value for decOrderQty > 1, for every order a separate importline should be done.
In that case every orderline get a different intOrderlineid in table SD_Orders and also a separate Vadain orderid.

Fields for intstatus, importdate, updatedate, vadainorderid and table id should be automatically filled at import. All SD orders are automatically confirmed directly.


Importfile  Bateaux.
Table id					SD_ORDERS.intSDOrderid	
lOrderId from VADAINORDER table 	SD_ORDERS.intVadainOrderId 
statusid (90 imported, 100 confirmed or 150 printed)	SD_ORDERS.intStatusId
getdate()				SD_ORDERS.dtmImportdate 		
getdate()				SD_ORDERS.dtmStatusdate 			
1	(fixed value)			SD_ORDERS.intProdukttype	
nom_du_vendeur			SD_ORDERS. chvCustomername
numero_commande			SD_ORDERS. chvCustordernr  
1	(case qty > 1 increasing)	SD_ORDERS.intCustorderline
code_barre_numerique			skip import
code_barre				SD_ORDERS. chvBarcode
nom_client				SD_ORDERS.chvClientname
gamme_tissu				SD_ORDERS. chvFabricname
couleur_tissu				SD_ORDERS. chvFabricColor
code_tissu				SD_ORDERS. chvFabric
largeur_store				SD_ORDERS. decWidth
hauteur_store				SD_ORDERS. decHeight
type_commande			SD_ORDERS. chvChaintype	
cote_de_commande			SD_ORDERS. chvControlside
type_de_finition			SD_ORDERS. chvBottomkind
type_de_fixation			SD_ORDERS. chvFixation
quantite_fixation_par_store		SD_ORDERS. decFixationqty
product_name				SD_ORDERS. chvProduktname
code_vadain				SD_ORDERS. chvFabricarticlenr
quantite				SD_ORDERS. decOrderqty

 
Calculation of fabric (for SD_ORDERS table): Orderkind Bateaux

For Bateaux (Blinds) there is no option for lining fabric, only main fabric need to be calculated.

The chvFabricarticlenr contains the fabric articlenumber from ARTICLE table. For this need to be checked the value for vFabrictype. In case value = ‘BN’ then it is Banen fabric,  in case NULL or KH then its Kamerhoog fabric.

Depending on this value the calculation can be done.

In case the fabric is Kamerhoog, then cuttingsize is decWidth+17 cm. Values in fields at moment of import get:

decFabricstrokes	=1
decFabricqty		= decWidth+17 cm
decFabricTotal		= decFabricstrokes* decFabricqty


in case the value for  chvBottomkind is vague or ponite there should be calculated 15 cm extra in field decFabricqty (so also in fabrictotal)


In case the fabric is Banen, then also the field nFabricsize need to be checked. In case NULL take 140 otherwise take the value from the field.

decFabricstrokes	= ROUNDUP((decWidth+17 cm)/ nFabricsize) 
example: decWidth = 180, nFabricsize= 140 , then calc = (180+17)/140 = 2

decFabricqty		= ROUNDUP (((decHeight/25)-1)*3)+decHeight
example: decHeight = 180, nFabricsize= 140 , then calc = (((180/25)-1)*3)+decHeight  = 201

decFabricTotal		= decFabricstrokes* decFabricqty

in case the value for  chvBottomkind is vague or ponite there should be calculated 15 cm extra in field decFabricqty (so also in fabrictotal)



 
Importfile Velum


Table id					SD_ORDERS.intSDOrderid	
lOrderId from VADAINORDER table 	SD_ORDERS.intVadainOrderId 
statusid (90 imported, 100 confirmed or 150 printed)	SD_ORDERS.intStatusId
getdate()				SD_ORDERS.dtmImportdate 		
getdate()				SD_ORDERS.dtmStatusdate 			
2	(fixed value)			SD_ORDERS.intProdukttype
nom_du_vendeur			SD_ORDERS. chvCustomername
numero_commande			SD_ORDERS. chvCustordernr  
1	(case qty > 1 increasing)	SD_ORDERS.intCustorderline
code_barre_numerique			skip import
code_barre				SD_ORDERS. chvBarcode
nom_client				SD_ORDERS. chvClientname
tissu					SD_ORDERS. chvFabric
gamme_tissu				SD_ORDERS. chvFabricname	
couleur_tissu				SD_ORDERS. chvFabricColor
largeur_store_mm/10			SD_ORDERS. decWidth	
hauteur_store	/10			SD_ORDERS. decHeight
espacement/10				SD_ORDERS. decSegmentHeight
nb_raidisseur				SD_ORDERS. numTunnels
dernier_velum	/10			SD_ORDERS. decLastsegment
longueur_de_perche/10 (case num val)	SD_ORDERS. chvPerche
quantite_perche			SD_ORDERS. decPercheqty
type_fixation				SD_ORDERS. chvFixation
quantite_fixation_par_store		SD_ORDERS. decFixationqty
couleur_rail_et_fixation		SD_ORDERS. chvRailColor
longueur_rail_mm/10			SD_ORDERS. decRailsize
product_name				SD_ORDERS.chvProduktname
code_vadain				SD_ORDERS. chvFabricarticlenr
quantite				SD_ORDERS. decOrderqty


Fields marked as /10 should be devided for import because they are in mm and should be in cm.
	
 
			
	
Calculation of fabric (for SD_ORDERS table): Orderkind Velum

For velum orderkind the fabric is calculated as:

The chvFabricarticlenr contains the fabric articlenumber from ARTICLE table. For this need to be checked the field nFabricsize, if null take 140.

Calculation of fabric:
IF ((decSegmentHeight* numTunnels)+ (numTunnels*5)  + decLastsegment ) <= nFabricsize
Then 

decFabricstrokes	=1
decFabricqty		= (decSegmentHeight* numTunnels)+ (numTunnels*5)  + decLastsegment )
decFabricTotal		= decFabricstrokes* decFabricqty

ELSE

decFabricstrokes	= ROUNDUP((decSegmentHeight* numTunnels)+ (numTunnels*5)  + decLastsegment )/ nfabricsize )
decFabricqty		= (decSegmentHeight* numTunnels)+ (numTunnels*5)  + decLastsegment )
decFabricTotal		= decFabricstrokes* decFabricqty

Example:

decSegmentHeight = 30
numTunnels = 12
decLastsegment30 
nFabricsize  = 140 

Then  calc is:

decFabricstrokes	= ROUNDUP((30* 12)+ (numTunnels*5)  + 30 )/ 140 ) = 4
decFabricqty		= (30* 12)+ (12*5)  + 30 ) = 450
decFabricTotal		= 4* 450 = 1800



 
Importfile Rideaux


Table id					SD_ORDERS.intSDOrderid	
lOrderId from VADAINORDER table 	SD_ORDERS.intVadainOrderId 
statusid (90 imported, 100 confirmed or 150 printed)	SD_ORDERS.intStatusId
getdate()				SD_ORDERS.dtmImportdate 		
getdate()				SD_ORDERS.dtmStatusdate 			
3	(fixed value)			SD_ORDERS.intProdukttype
nom_du_vendeur			SD_ORDERS. chvCustomername
numero_commande			SD_ORDERS. chvCustordernr  
1	(case qty > 1 increasing)	SD_ORDERS.intCustorderline
code_barre_numerique			skip import
code_barre				SD_ORDERS. chvBarcode
nom_client				SD_ORDERS. chvClientname
gamme_tissu				SD_ORDERS. chvFabricname
couleur_tissu				SD_ORDERS. chvFabricColor
code_tissu				SD_ORDERS. chvFabric
largeur_store				SD_ORDERS. decWidth
hauteur_store				SD_ORDERS. decHeight
largeur_a_plat				SD_ORDERS. decWidthFlat
coeff_d_ampleur			SD_ORDERS. decCoefficient
type_ouverture			`	SD_ORDERS. chvPiecePair
tete					SD_ORDERS.chvTopdescription
type_doublure				SD_ORDERS.chvLining
embrasse				*
product_name				SD_ORDERS.chvProduktname
code_vadain				SD_ORDERS. chvFabricarticlenr
doublure_code_vadain                 	SD_ORDERS. chvLiningarticlenr
in case chvLining = ‘sans doublure’ then chvLiningarticlenr =  NULL
in case chvLining = ‘Doublure tamisante blanche’ then chvLiningarticlenr comes from the column 
SD_LININGFABRICS.chvLiningNormal where the chvFabricarticlenr = SD_LININGFABRICS.chvArticlenr
(so depends on the main fabric)
In case chvLining = ‘Doublure tamisante - tissu assorti’ then chvLiningarticlenr = chvFabricarticlenr
(so the same as the main fabric)
In case chvLining = ‘Doublure Thermique (hiver)’ then chvLiningarticlenr comes from the column 
SD_LININGFABRICS.chvLiningDark where the chvFabricarticlenr = SD_LININGFABRICS .chvArticlenr
And value in chvLiningside = hiver
(depends on main fabric article nr)
In case chvLining = ‘Doublure Thermique (ete)’ then chvLiningarticlenr comes from the column 
SD_LININGFABRICS.chvLiningDark where the chvFabricarticlenr = SD_LININGFABRICS .chvArticlenr
And value in chvLiningside = ete
(depends on main fabric article nr)

Quantite				SD_ORDERS. decOrderqty

*chvEmbrassetype:
In case embrasse value = Sans embrasse, leave the field chvEmbrassetype empty.
In case embrasse value <> Sans embrasse, there should be created a new line in table for the embrasse only, embrasse orders should be separated from the curtain order.

 
Creating of embrasse line
Table id					SD_ORDERS.intSDOrderid	
lOrderId from VADAINORDER table 	SD_ORDERS.intVadainOrderId 
statusid (90 imported, 100 confirmed or 150 printed)	SD_ORDERS.intStatusId
getdate()				SD_ORDERS.dtmImportdate 		
getdate()				SD_ORDERS.dtmStatusdate 			
4	(fixed value)			SD_ORDERS.intProdukttype
nom_du_vendeur*			SD_ORDERS. chvCustomername
numero_commande*			SD_ORDERS. chvCustordernr  
increasing from curtain order		SD_ORDERS.intCustorderline
code_barre_numerique			skip import
code_barre*				SD_ORDERS. chvBarcode
nom_client*				SD_ORDERS. chvClientname
gamme_tissu*				SD_ORDERS. chvFabricname
couleur_tissu*				SD_ORDERS. chvFabricColor
code_tissu*				SD_ORDERS. chvFabric
largeur_store				SD_ORDERS. decWidth
hauteur_store				SD_ORDERS. decHeight
largeur_a_plat				skip import
coeff_d_ampleur			skip import
type_ouverture			`	skip import
tete					skip import
type_doublure				skip import
embrasse				SD_ORDERS. chvEmbrassetype
SD_ORDERS. chvEmbrasseqty
Embrasse				SD_ORDERS.chvProduktname
code_vadain*				SD_ORDERS. chvFabricarticlenr
Quantite				1

Fields marked with * come from the curtain order

put value in field chvEmbrassetype.
Embrasseqty :
If embrasse value <> Sans embrasse and  chvPiecePair of curtainorder= like ‘%1 pan%’  then 1
If embrasse value <> Sans embrasse and  chvPiecePair of curtainorder = like ‘%2 pan%’  then 2
Else 2

	

 
Orderkind Rideaux

Rideaux curtains can be ordered with Lining. Also extra can come embrasse on this orders.
In case the value for embrasse <> ‘Sans Embrasse’ then a new order need to be created for every curtain of this line (sometimes when orderqry > 1 and embrasses are also, then as well more lines for curtains need to come as well the same amount of lines for embrasse order.

Curtains:
Calculation main fabric:

First should be checked
The chvFabricarticlenr contains the fabric articlenumber from ARTICLE table. For this need to be checked the value for vFabrictype. In case value = ‘BN’ then it is Banen fabric,  in case NULL or KH then its Kamerhoog fabric.

Second the fabrictype need to be checked.
In case ARTICLE table the field ISNULL(intFabrictypeid,1) is in  3 or 4 then its Vitrage fabric, else Normal.

Third need to be checked if its piece or pair of curtains
If chvPiecePair = like ‘%1 pan%’  then Piece
If chvPiecePair = like ‘%2 pan%’  then pair

Fourt, in case the fabric is Banen.
the field nFabricsize need to be checked. In case NULL take 140 otherwise take the value from the field.



Calculation will be:
decFabricstrokes :	
In case Kamerhoog fabric:
In case chvPiecePair = Pair then value = 2
In case chvPiecePair = Piece then value = 1

In case Banen fabric:
In case chvPiecePair = Pair
		In case Vitrage: ROUNDUP(((decWidth*decCoefficient) +12)/nFabricsize
		In case Normal: ROUNDUP(((decWidth*decCoefficient) +20)/nFabricsize
In case chvPiecePair = Piece
		In case Vitrage: ROUNDUP(((decWidth*decCoefficient) +6)/nFabricsize
		In case Normal: ROUNDUP(((decWidth*decCoefficient) +10)/nFabricsize

 
decFabricqty:
In case Kamerhoog fabric 
In case chvPiecePair = Pair
		In case Vitrage: (decWidth*decCoefficient) +12
		In case Normal: (decWidth*decCoefficient) +20
In case chvPiecePair = Piece
		In case Vitrage: (decWidth*decCoefficient) +6)
		In case Normal: (decWidth*decCoefficient) +10

In case Banen fabric:
In case chvProduktname like:
‘%Fronc%’ then decHeigt + 32
‘%Oeillet%’ then decHeigt + 35
‘%Pattes%’ then decHeigt + 70
‘%1 pli %’ then decHeigt + 33
‘%2 pli %’ then decHeigt +33
‘%Fourea%’ then decHeigt +35
‘%plats %’ then decHeigt +36
‘%Plisse %’ then decHeigt +33

decFabricTotal		= decFabricstrokes* decFabricqty

Calculation Lining fabric:

First should be checked
The chvLiningarticlenr contains the fabric articlenumber from ARTICLE table. For this need to be checked the value for vFabrictype. In case value = ‘BN’ then it is Banen fabric,  in case NULL or KH then its Kamerhoog fabric.

Second the fabrictype need to be checked.
In case ARTICLE table the field ISNULL(intFabrictypeid,1) is in  3 or 4 then its Vitrage fabric, else Normal.

Third need to be checked if its piece or pair of curtains
If chvPiecePair = like ‘%1 pan%’  then Piece
If chvPiecePair = like ‘%2 pan%’  then pair

Fourt, in case the fabric is Banen.
the field nFabricsize need to be checked. In case NULL take 140 otherwise take the value from the field.


Calculation will be:
decLiningstrokes :	
In case Kamerhoog fabric:
In case chvPiecePair = Pair then value = 2
In case chvPiecePair = Piece then value = 1

In case Banen fabric:
In case chvPiecePair = Pair
		In case Vitrage: ROUNDUP(((decWidth*decCoefficient) +12)/nFabricsize
		In case Normal: ROUNDUP(((decWidth*decCoefficient) +20)/nFabricsize
In case chvPiecePair = Piece
		In case Vitrage: ROUNDUP(((decWidth*decCoefficient) +6)/nFabricsize
		In case Normal: ROUNDUP(((decWidth*decCoefficient) +10)/nFabricsize

decLiningqty:
In case Kamerhoog fabric 
In case chvPiecePair = Pair
		In case Vitrage: (decWidth*decCoefficient) +12
		In case Normal: (decWidth*decCoefficient) +20
In case chvPiecePair = Piece
		In case Vitrage: (decWidth*decCoefficient) +6)
		In case Normal: (decWidth*decCoefficient) +10


In case Banen fabric:
In case chvProduktname like:
‘%Fronc%’ then decHeigt + 28
‘%Oeillet%’ then decHeigt + 30
‘%Pattes%’ then decHeigt + 20
‘%1 pli %’ then decHeigt + 28
‘%2 pli %’ then decHeigt +28
‘%Fourea%’ then decHeigt +28
‘%plats %’ then decHeigt +30
‘%Plisse %’ then decHeigt +30

decLiningTotal		= decLiningstrokes* decLiningqty


Embrasse calculation:

First should be checked
The chvFabricarticlenr contains the fabric articlenumber from ARTICLE table. For this need to be checked the value for vFabrictype. In case value = ‘BN’ then it is Banen fabric,  in case NULL or KH then its Kamerhoog fabric.



Calculation:
decFabricstrokes = 1
decFabricqty = 
in case chvEmbrassetype  like ‘%70%’ then 
	In case Banen fabric then 15 *  chvEmbrasseqty
	In case Kamerhoog fabric then 75 
in case chvEmbrassetype  like ‘%90%’ then
	In case Banen fabric then 30 *  chvEmbrasseqty
	In case Kamerhoog fabric then  95

decFabricsTotal		= decFabricstrokes* decFabricqty




Screens:

Screen handling

Screen handling should be simulair to the DrapeUk and carpetright module screen.
Name of Menu option should be Stores Discount and name of screen also.
 
Stocktype (Voorraadtype)
In the screen we need option for selecting stocktype. This depends on the field chvFabricartnr.
In case the chvFabricartnr contains an articlenumber which is in Article DB as articlekind 1 or 15 or 16 the stock is for Vadain so the orders should appear in Voorraadtype VADAIN. In all other cases the voorraadtype should be SHOP, default voorraad type = Stock Vadain.

At the moment of import all orders should be automatically confirmed. If due some reason the order can not be confirmed it remains in imported.

Confirmed orders are shown in Bevestigd (confirmed), After printing user can change status to Printed.

Searching should be possible on nOrdernumber (Vadain order), chvCustreference (Customer reference) , chvCustordernr  (Customer order)
Fields to show in grid:
Field				Title
nOrdernumber 			Vadain order
chvCustreference		chvClientname
chvCustordernr  		Custorder
intCustorderline		Custorderline
intProdukttype			Produkt
case:
1)	Blind
2)	Velum
3)	Curtain
4)	Embrasse
chvProduktname		Producttype
chvFabricarticlenr		Fabric
chvLiningArtnr			Lining
decHeight			Height
decWidth			Width
dtmImportdate			Import date
Confirmation:

Confirmation of the orders:
All orders should be confirmed automatically in Vadain tables.
Debtornr		always = 604514
Ordernumber		should be stored in setuptable for STORESDISCOUNT ordernumber. (875000000)
cCommissionname 	< chvBarcode>
cRoomname		< chvClientname >
Hangertype		default hangertype for the debtor in debtor table
HangerQty 		always  1
Status 			when confirmed always = 100, after printing 150


Article part:

For the articlepart need to be checked few fields and tables.

Handling fabrics :

Main fabric
If the article in field  chvFabricarticlenr exists in ARTICLE table and have articlekind 1or 16 there need to be created a record in the ORDERLINE, ORDERLINE_ARTICLE for this article. 
Automatically need to be created a record for this in ORDERFABRIC table.

In case the article in field  chvFabricarticlenr exists in ARTICLE table and have articlekind 15 only in ORDERFABRIC table there needs to be created a record.

Qty for both cases of  this record will be decFabricTotal /100  for ORDERLINE and decFabricTotal for ORDERFABRIC (cos difference in meters/cm in this tables)


Lining fabric
If the article in field  chvLiningarticlenr exists in ARTICLE table and have articlekind 1or 16 there need to be created a record in the ORDERLINE, ORDERLINE_ARTICLE for this article. 
Automatically need to be created a record for this in ORDERFABRIC table.

In case the article in field  chvLiningarticlenr exists in ARTICLE table and have articlekind 15 only in ORDERFABRIC table there needs to be created a record.

Qty for both cases of  this record will be decLiningTotal /100  for ORDERLINE and decLiningTotal for ORDERFABRIC (cos difference in meters/cm in this tables)

For all fabrics count that in case not exists in ARTICLE table in articlekind 1, 15, 16, its shop stock and we don’t need to import in this tables.

Price for all items comes from price structure of AtelierNet
 

Confectionarticles								
 
chvArticlenr
in case intProdukttype = 1 (blind) for article the field SD_ORDERS.chvChaintype should be checked.
in case intProdukttype = 2 (velum) there is only one record, value SD_ORDERS.chvarticlenr is NULL
in case intProdukttype = 4 (embrasse) for article the field SD_ORDERS.chvEmbrassetype should be checked.

In case intProdukttype = 1 for the bottom handling also an extra article is calculated in the same order, so not in separate order. 
For this record intProdukttype = 5

in case intProdukttype = 5 (bottom) for article the field SD_ORDERS. chvBottomkind should be checked.

There is no difference for lining  banen, kamerhoog fabrics for confection prices for 1, 2 and 4, 5

in case intProdukttype = 3 (curtain) the field SD_ORDERS.chvTopdescription should be checked.
In case of chvLiningarticlenr is not null, the order has lining. In that case the article/pricecheck need to be done for as well the main fabric as lining, which results in 2 records for articleids. Both records should be handled separate for the order. 

In case the values don’t exists, give error message about this in import report and leave the order as not confirmed in Stores discount orderscreen screen.

inyBNKH (only intProdukttype = 3)
To declare the value for inyBNKH, there need to be checked if chvFabricarticlenr exists in ARTICLE table where articlekind in (1, 15, 16). If exists the field vFabrictype should be checked.
If value = KH then value for  inyBNKH = 0. In all other cases value = 1

numMaxsizeBN (only intProdukttype = 3)
In case inyBNKH = 1 the value for nFabricsize should be checked.
In case the value  > =200 then take 400 as value here, in case the value < 200 or empty take 200 for numMaxsizeBN  
If inyBNKH =0 take numMaxsizeBN = 999

inyLining (only intProdukttype = 3)
In case chvLiningarticlenr value for inyLining = 255, else 0

inyMakingtype (only intProdukttype = 3)
in case the ATICLE.intFabrictypeId for the chvFabricarticlenr  in (3,4) then value =2 else 1

Above checks will result in 1 intArticleid from SD_ARTICLES which remains for confection.
this intArticleid should be checked in  SD_ARTICLESVADAIN

in there the Vadain article id or ids will be found which should be put in ORDERLINE_ARTICLE for this order.




ConfectionQty	
Qty depends on intPricetype of SD_ ARTICLESVADAIN

In case intPricetype of the record = 1 (banen fabrics)

in case value for chvPiecePair = like ‘%1 pan%’  ,then the  value decFabricstrokes is the qty

in case value for chvPiecePair = like‘%2 pan%’   ,then the  value decFabricstrokes need to be devided by 2, rounded up (so 1.25 gets 2) and multiplied by 2 after roundup.
Example: case chvFabricstrokes = 3
Then gets 3/2 = 1.5. This should be rounded up to 2, which after multiple with 2 results in 4. Qty for this case gets 4.

In case intPricetype of the record = 2( kamerhoog fabrics)
Value for quantity will be decFabricTotal / 100 (to get meters)

In case intPricetype of the record = 3 (lining record)

in case value for chvPiecePair = like ‘%1 pan%’  ,then the  value decLiningtrokes is the qty
in case value for chvPiecePair = like‘%2 pan%’   ,then the  value decLiningstrokes need to be devided by 2, rounded up (so 1.25 gets 2) and multiplied by 2 after roundup.
Example: case decLiningstrokes = 3
Then gets 3/2 = 1.5. This should be rounded up to 2, which after multiple with 2 results in 4. Qty for this case gets 4.

In case intPricetype of the record = 4
Used for embrasse only, take the value from case decEmbrasseqty as qty. (can be 1 or 2)

In case intPricetype of the record = 5
Used for embrasse only, take the value from case decEmbrasseqty as qty. (can be 1 or 2)

In case intPricetype of the record > 100
if > 100 then it it a foldcurtain and qty = always 1. For this orders the price comes not from Vadain structure but this need to be checked  in the SD_PRICEMATRIX table.
Check in there the intPricetype and the decHeight and decWidth of the curtain. Take the first record which >= the height value for decHeight and take the first field from decWidhtxxx which >= then decWidth to get the correct price.  

In case intPricetype of the record > 200
if > 200 then it it a bottom of a foldcurtain and qty = always 1. For this orders the price comes not from Vadain structure but this need to be checked  in the SD_PRICEMATRIX table.
Check in there the intPricetype and the decWidth of the curtain (for height there is only 1 record). Take the first record for decHeight and take the first field from decWidhtxxx which >= then decWidth to get the correct price.  

			
Prices comes from AtelierNet structure. The foldcurtains (blinds) will be manually pricearticles and price comes from the SD_PRICEMATRIX table


Order report.
Top of report:
For every intProdukttype the top half of the report is the same :
 
Bottom of report:
Bottom half is partly also the same for each orderkind

 
1	dtmImportdate as dd-mm-yyyy
2	Vadain ordernumber (nOrdernumber from VADAINORDER table)
3	chvFabricarticlenr
4	Vadain description for main fabric (cDescription from ARTICLE table)
5	nFabricsize (for main fabric) + text cm
6	decPattern (for main fabric) + text cm
7	<decfabricstrokes> x < decFabricqty> = <decFabricTotal>
8	chvLiningarticlenr (if not null)
9	Vadain description for lining fabric (cDescription from ARTICLE table) (if artnr not null)
10	nFabricsize (for lining fabric) + text cm(if artnr not null)
11	decPattern (for lining fabric) + text cm(if artnr not null)
12	<decLiningstrokes> x <decLiningqty> = <decLiningTotal>
 
Only last part of the report is different per produkttype.
For intProdukttype 1 (blinds)
 
13	Vadain confection article number
14	cDescription of confection article number
15	chvControlside (case when GAUCHE then LEWA, case DROITE then PRAWA)
16	decHeight + text cm
17	decWidth + text cm
18	decOrderqty
19	intcustorderline / total orders (count chvBarcode) (same as top of report)
20	decWidth + 6 + text cm
	

For intProdukttype 2 (velum)
 
For values 13-19 see intProdukttype = 1 for description




For intProdukttype 3 (curtains)
 
For values 13-19 see intProdukttype = 1 for description

For intProdukttype 4 (embrasse)
 
For values 13-19 see intProdukttype = 1 for description
