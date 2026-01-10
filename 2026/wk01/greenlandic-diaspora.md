# Tidy Tuesday 2026W1: Greenlandic Diaspora


# Tidy Tuesday 2026W1: The Greenlandic Diaspora

The theme for this week was ‘Bring your own data,’ and with that in mind
I decided to do a visualization about something on my mind recently:
Greenland🇬🇱. I live in Denmark, where much of the Greenlandic diaspora
outside of Greenland proper resides. And I thought that this is a story
that I would like to communicate– that there is a Greenlander community
that lives and breathes beyond the island nation.

> Initial Disclaimer: They style of this blog is inspired by the recent
> [**How to draw the Economist-style graph with ggplot2 in
> R?**](https://ozancanozdemir.github.io/r/how-to-draw-economist-type-chart-with-ggplot2-in-R/)
> post by [Ozancan
> Ozdemir](https://www.linkedin.com/in/https://www.linkedin.com/in/ozancan-%C3%B6zdemir-40b94768/)
> and [Georgios Karamanis](https://github.com/gkaramanis)’ tidytuesday
> [GitHub repo](https://github.com/gkaramanis/tidytuesday/tree/master).

![](images/paste-8.png)

## Problem 1: Who is a Greenlander?

Chances are you too have heard of the big island in the North Atlantic
called Greenland. But *who* is a *Greenlander*? The indigenous people of
Greenland are of [Inuk/Inuit](https://en.wikipedia.org/wiki/Inuit)
origin. From the 18th century, Denmark (previously Denmark-Norway)
established [colonial administration over the
island](https://en.wikisource.org/wiki/1911_Encyclop%C3%A6dia_Britannica/Egede,_Hans).
While Danish colonizers brought literacy and many amenities to the
island, this regrettably came at the cost of the indigenous populations’
natural resources and sovereignty. And worse yet, it came with racism.

Identity is a very sensitive issue in Greenland, and that comes from a
tragically racist past. While initially Norwegian and Danish colonizers
sought to trade with and/or christianise the natives, later [racial
seggregation](https://trap.gl/en/historie/the-colonial-period-until-the-war-years/?utm_source=ididntmakethisup)
came into effect restricting marriages between the Inuit and Europeans
(barring those of mixed ancestry). This attitude later gave way to
assimilationist attitudes where the natives were expected to ‘become
Danish’. This ranged from harmful steoretypes that ‘native men would
offer their wives to the Europeans’ to [the systematic forced birth
control of Greenlandic women](https://en.wikipedia.org/wiki/Spiral_case)
as recent as the 1970’s. Even today, it’s not uncommon that we see the
subversion of native identity in Greenland. As I wrote above, the
natives of Greenland are related to the Inuit, but they are divided into
sub-communities, the most prominent of which are the *Kalaallit* of West
Greenland. And as a consequence of seggregation and assimilation, today
many Greenlanders might speak Greenlandic but have mixed
Danish-Kalaallit ancestry. Not to mention, that many Danes born in
Europe continue migrating to Greenland for mining and fishing jobs. This
subversion of the Greenlandic identity has alienated some of the people
from their own land — thousands of Greenlanders have moved away from
their ancestral land to Denmark looking for education, work, or services
not available at home.

Today, *Greenlander* refers to any inhabitant of Greenland. Or perhaps
anyone born on Greenland, as a *Greenlander* is not necessarily a
*Greenlandic national*. Greenland and Denmark are still wrestling with a
lot of heavy questions, but Greenlanders have fought hard for and
achieved recognition. This came with [Home Rule for
Greenland](https://trap.gl/en/historie/home-rule-1979%e2%80%912008/) in
1979 and further autonomy through the 2008 [Greenland Self-Government
Act](https://en.wikipedia.org/wiki/2008_Greenlandic_self-government_referendum).
Greenland and Denmark today still share many institutions and ties but
Greenland is trending closer to national sovereignty. Those shared
institutions continue to pull in Greenlanders for education, or work,
sustaining the diaspora networks between Greenland and Denmark. And
those Greenlanders who have now established livelihoods in Denmark, are
surely also part of the answer to `Who is a Greenlander?`.

### Solution

This is a question which will entail working with multiple data sources,
as most diaspora projects often demand.

## Problem 2: How can we find out where Greenlanders live?

**‘Where in the world do Greenlanders live?’** is not a statistic that
is regularly tracked. Afterall, one meaning of the word
[statistic](https://www.etymonline.com/word/statistics) is data
representing a given <u>*state*</u>. So obviously, most Greenlanders
live in the state of Greenland and [per Statbank Greenland
\[BEESTB\]](#0) there are **56 542** (Jan 1 2025) people currently
living in the island nation. But this is an incomplete story, that
sidesteps Greenland’s relationship with Europe. To get the big picture,
we would have to consider several, distinct states.

I will take a bit of shortcut, instead of considering <u>**all
countries**</u>, and start from the
[Greenlanders](https://en.wikipedia.org/w/index.php?title=Greenlanders&oldid=1327002498)
Wikipedia page. Here we see that most of the Greenlandic diaspora is
based in Denmark, with a few 100 Greenlanders scattered across North
America, the North Atlantic and Europe. So I will make a compromise, I
will look into Denmark’s statistics together with Greenland- bundling
the remaining population as ‘Rest of the World’.

![](images/paste-1.png)

Denmark’s national statistics portal is [STATISTICS
DENMARK](https://www.dst.dk/en/), which I have been very satisfied with
when working with in the past. [Population
statistics](https://www.dst.dk/en/Statistik/emner/borgere/befolkning/befolkningstal)
are often captured at the
[municipality](https://en.wikipedia.org/wiki/Municipalities_of_Denmark)
level, meaning one can get a good idea of the urban situation on matters
like population growth, labor statistics and life expectancy. However, I
was disheartened to find out that Greenland is excluded from my usual
go-to tables: [FOLK1B: Population at the first day of the quarter by
region, sex, age (5 years age groups) and citizenship
(2008Q1-2025Q4)](https://www.statbank.dk/statbank5a/SelectVarVal/Define.asp?MainTable=FOLK1B&PLanguage=1&PXSId=0&wsid=cftree "FOLK1B: Population at the first day of the quarter by region, sex, age (5 years age groups) and citizenship")
and [FOLK1C: Identical, but stratified by ancestry and country of origin
(2008Q1-2025Q4)](https://www.statbank.dk/statbank5a/SelectVarVal/Define.asp?MainTable=FOLK1C&PLanguage=1&PXSId=0&wsid=cftree "FOLK1C: Population at the first day of the quarter by region, sex, age (5 years age groups), ancestry and country of origin").

Instead, Greenlanders have been assigned table
[BEF5G](http://www.statbank.dk/BEF5G): People born in Greenland and
living in Denmark 1. January by sex, age and parents place of birth.
This table is much more concerned on ancestry, a contentious topic as I
wrote above. According to BEF5G, there are **17 466 (Jan 1 2025)**
Greenlanders living in Denmark in all. However, this table does not show
which municipalities Greenlanders tend to live in.

![](images/paste-2.png)

And this is concerning, because Greenlandic discourse in Denmark has
certain assumptions of which cities are strongly tied to ‘Greenland’.
For example, when a flight route opened between 🇬🇱Nuuk and 🇩🇰Aalborg
[back in
2025](https://www.dr.dk/nyheder/indland/nyt-fly-fra-groenland-kommune-frygter-flere-udsatte),
the municipality administration protested over concerns that
economically vulnerable Greenlanders would immigrate to Aalborg more
frequently. I would rather see it as a civic duty to offer the
Greenlandic population a table at the municipality-level.

Clearly I’m not the only person with this concern, as Statbank Greenland
does in fact track data for [Greenlanders in Denmark
\[GDE1GDO\]](https://bank.stat.gl/pxweb/en/Greenland/Greenland__GD/GDX1GDO.px/).
Although it’s updated less frequently (last updated 2023), table GDE1GDO
offers an overview of what parts of Denmark Greenlanders reside. In
addition to municipalities, several other groupings such as
‘Surroundings of Copenhagen’ are also included.

![](images/paste-3.png)

### Solution

Statbank Greenland will be my starting point, seeing as this is the only
data source where I can find population counts for the municipalities of
Denmark and also Greenland (more on that later). For the rest of the
world, I will use the figures as written on Wikipedia.

## Loading Libraries

``` r
#install.packages(c(
#    "httr", "pxR","jsonlite",
#    "tidyverse",
#    "sf", "patchwork",
#    "ggrepel", "dplyr", "ggspatial",
#    "qrcode",
#    "ggtext", "ggthemes", "showtext")) # Uncomment as needed

library(httr)      #API Request
library(pxR)       #For the rare PX (PC-Axis) data format
```

    Loading required package: stringr

    Loading required package: reshape2

    Loading required package: jsonlite

    Loading required package: plyr

``` r
library(sf)        #Simple Figures
```

    Linking to GEOS 3.12.1, GDAL 3.8.4, PROJ 9.4.0; sf_use_s2() is TRUE

``` r
library(jsonlite)  #JSON Manipulation
library(tidyverse) #It ain't tidytuesday without tidyverse
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.1.4     ✔ purrr     1.1.0
    ✔ forcats   1.0.1     ✔ readr     2.1.5
    ✔ ggplot2   4.0.0     ✔ tibble    3.3.0
    ✔ lubridate 1.9.4     ✔ tidyr     1.3.1

    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::arrange()   masks plyr::arrange()
    ✖ purrr::compact()   masks plyr::compact()
    ✖ dplyr::count()     masks plyr::count()
    ✖ dplyr::desc()      masks plyr::desc()
    ✖ dplyr::failwith()  masks plyr::failwith()
    ✖ dplyr::filter()    masks stats::filter()
    ✖ purrr::flatten()   masks jsonlite::flatten()
    ✖ dplyr::id()        masks plyr::id()
    ✖ dplyr::lag()       masks stats::lag()
    ✖ dplyr::mutate()    masks plyr::mutate()
    ✖ dplyr::rename()    masks plyr::rename()
    ✖ dplyr::summarise() masks plyr::summarise()
    ✖ dplyr::summarize() masks plyr::summarize()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(dplyr)

library(ggtext) #Fonts
library(ggthemes)
library(showtext)
```

    Loading required package: sysfonts
    Loading required package: showtextdb

``` r
library(ggplot2)
library(ggrepel)
library(patchwork)
library(R.utils)
```

    Loading required package: R.oo
    Loading required package: R.methodsS3
    R.methodsS3 v1.8.2 (2022-06-13 22:00:14 UTC) successfully loaded. See ?R.methodsS3 for help.
    R.oo v1.27.1 (2025-05-02 21:00:05 UTC) successfully loaded. See ?R.oo for help.

    Attaching package: 'R.oo'

    The following object is masked from 'package:R.methodsS3':

        throw

    The following objects are masked from 'package:methods':

        getClasses, getMethods

    The following objects are masked from 'package:base':

        attach, detach, load, save

    R.utils v2.13.0 (2025-02-24 21:20:02 UTC) successfully loaded. See ?R.utils for help.

    Attaching package: 'R.utils'

    The following object is masked from 'package:tidyr':

        extract

    The following object is masked from 'package:jsonlite':

        validate

    The following object is masked from 'package:utils':

        timestamp

    The following objects are masked from 'package:base':

        cat, commandArgs, getOption, isOpen, nullfile, parse, use, warnings

``` r
library(ggspatial)

library(stringr) #String processing
library(stringi)

library(qrcode)
```

## Loading Data Sets

As a reminder we are downloading the BEESTB and GDE1GDO tables from
Statbank Greenland. Feel free to re-adapt this code if you would like to
consider an alternative time frame.

``` r
#Table: Population in Municipalities January 1st 1977-2025 [BEESTB]
#API Request generated from  https://bank.stat.gl/pxweb/en/Greenland/Greenland__BE__BE01__BE0120/BEXSTB.px/table/tableViewLayout1/

url <- "https://bank.stat.gl:443/api/v1/en/Greenland/BE/BE01/BE0120/BEXSTB.px"

# Load the json payload into R
# Note! Using list("2025") instead of c("2025") forces a JSON array
payload <- list(
  query = list(
    list(
      code = "municipality",
      selection = list(
        filter = "item",
        values = c("GRL", "955", "956", "957", "959", "960", "961")
      )
    ),
    list(
      code = "time",
      selection = list(
        filter = "item",
        values = list("2025") # using list() ensures this becomes ["2025"]
      )
    )
  ),
  response = list(
    format = "px"
  )
)

# Make the POST request
response <- POST(
  url, 
  body = payload, 
  encode = "json",
  verbose() # Optional: prints details to console for debugging
)
```

``` r
# Retrieve the content
# Charset is Windows-1252
result_text <- content(response, "text", encoding = "Windows-1252")

# Ah yes, now to handle the .px file
px_file <- "BEXSTB_2025_municipalities.px"
writeBin(result_text, px_file)
px <- read.px(px_file)
```

    Warning in scan(filename, what = "character", sep = "\n", quiet = TRUE, :
    embedded nul(s) found in input

``` r
gl_mun_pop <- px %>%
  as.data.frame() %>%
  as_tibble()

glimpse(gl_mun_pop)
```

    Rows: 7
    Columns: 3
    $ time         <fct> 2025, 2025, 2025, 2025, 2025, 2025, 2025
    $ municipality <fct> Total, Kommune Kujalleq, Kommuneqarfik Sermersooq, Qeqqat…
    $ value        <dbl> 56542, 6110, 24229, 9179, 5969, 10989, 66

    Rows: 7
    Columns: 3
    $ time         <fct> 2025, 2025, 2025, 2025, 2025, 2025, 2025
    $ municipality <fct> Total, Kommune Kujalleq, Kommuneqarfik Sermersooq, Qeqqat…
    $ value        <dbl> 56542, 6110, 24229, 9179, 5969, 10989, 66

``` r
#Table: Persons born in Greenland living in Denmark by region (2007-2023) [GDE1GDO]
#API Request generated from  https://bank.stat.gl/pxweb/en/Greenland/Greenland__GD/GDX1GDO.px/table/tableViewLayout1/

url <- "https://bank.stat.gl:443/api/v1/en/Greenland/GD/GDX1GDO.px"

# Load the json payload into R
# Note! Using list("2023") instead of c("2023") forces a JSON array
payload <- payload <- list(
  query = list(
    list(
      code = "municipality",
      selection = list(
        filter = "item",
        values = c(
          "LA","L1","101","147","155","185","L2","151","153","157","159","161","163",
          "165","167","169","173","175","183","187","L3","190","201","210","217","219",
          "223","230","240","250","260","270","L4","400","L5","253","259","265","269",
          "350","L6","306","316","320","326","329","330","336","340","360","370","376",
          "390","L7","410","420","430","440","450","461","479","480","482","492","L8",
          "510","530","540","550","561","563","573","575","580","607","621","630","L9",
          "615","706","707","710","727","730","740","741","746","751","766","L10",
          "657","661","665","671","756","760","779","791","L11","773","787","810","813",
          "820","825","840","846","849","851","860"
        )
      )
    ),
    list(
      code = "time",
      selection = list(
        filter = "item",
        values = list("2023")
      )
    )
  ),
  response = list(format = "px")
)

# Make the POST request
response <- POST(
  url, 
  body = payload, 
  encode = "json",
  verbose() # Optional: prints details to console for debugging
)
```

``` r
# Retrieve the content
# Charset is Windows-1252
result_text <- content(response, "text", encoding = "Windows-1252")

# Ah yes, now to handle the .px file
px_file <- "GDX1GDO_2025_municipalities.px"
writeBin(result_text, px_file)
px <- read.px(px_file)
```

    Warning in scan(filename, what = "character", sep = "\n", quiet = TRUE, :
    embedded nul(s) found in input

``` r
dk_mun_pop <- px %>%
  as.data.frame() %>%
  as_tibble()

glimpse(dk_mun_pop)
```

    Rows: 110
    Columns: 3
    $ time         <fct> 2023, 2023, 2023, 2023, 2023, 2023, 2023, 2023, 2023, 202…
    $ municipality <fct> Danmark, Byen KÃ¸benhavn, KÃ¸benhavn, Frederiksberg, Drag…
    $ value        <dbl> 17079, 2206, 1887, 221, 24, 74, 860, 64, 52, 103, 151, 30…

    Rows: 110
    Columns: 3
    $ time         <fct> 2023, 2023, 2023, 2023, 2023, 2023, 2023, 2023, 2023, 202…
    $ municipality <fct> Danmark, Byen KÃ¸benhavn, KÃ¸benhavn, Frederiksberg, Drag…
    $ value        <dbl> 17079, 2206, 1887, 221, 24, 74, 860, 64, 52, 103, 151, 30…

``` r
# For the rest of world data, I will enter this by hand based on the above Wikipedia snapshot.
# https://en.wikipedia.org/w/index.php?title=Greenlanders&oldid=1327002498

rotw_pop <- tibble(
  country <- c('USA','Norway','Faroe Islands','Iceland','Canada','The Netherlands'),
  value = c(352, 293, 163, 65, 55, 14)
)

glimpse(rotw_pop)
```

    Rows: 6
    Columns: 2
    $ `country <- ...` <chr> "USA", "Norway", "Faroe Islands", "Iceland", "Canada"…
    $ value            <dbl> 352, 293, 163, 65, 55, 14

    Rows: 6
    Columns: 2
    $ `country <- ...` <chr> "USA", "Norway", "Faroe Islands", "Iceland", "Canada"…
    $ value            <dbl> 352, 293, 163, 65, 55, 14

## Fonts

``` r
# Using Commissioner as Font
font_add_google("Commissioner","Commissioner") ## import font from Google
showtext_auto() ## activate showtext
```

## Theme

My idea here is to render an annotated choropleth to show how the
Greenlandic population is distributed between Greenland and Denmark.
Within that theme, my inspiration is the flag of Greenland 🇬🇱 so it
would make sense to have a color span that goes from white to red.

``` r
COLOR_gradient_low <- '#FFFFFF'
COLOR_gradient_high <- '#C60C30'
```

## Maps for Greenland and Denmark

Can’t plot geographic data without a map! Fortunately, I have done some
data visualization work on Denmark before so I knew where I could find a
map for that. The Danish Data Supply’s
[INSPIRE](https://dataforsyningen.dk/data/992) dataset will often get
the job done, although it’s not the easiest to find. Better add it to
your bookmarks!

### Denmark

``` r
# Download a GPKG file for Denmark
# this is a dataset with geometric information for drawing a map of Denmark
# The Map is divided into Administrative Units
# More info: https://dataforsyningen.dk/data/992
url  <- "https://ftp.sdfe.dk/main.html?download&weblink=60a0dc5e27d9561a3d761e876cb2684d&realfilename=DK%5FAdministrativeUnit%2Ezip"
dest <- file.path("data", "DK_AdministrativeUnit.zip")   # change folder if desired
exdir <- "data/au_inspire"                               # extraction folder

dir.create(dirname(dest), showWarnings = FALSE, recursive = TRUE)
dir.create(exdir, showWarnings = FALSE, recursive = TRUE)

# Download (binary mode)
if (!file.exists(dest)) {
  download.file(url, destfile = dest, mode = "wb")
}

# List contents first (optional), then unzip only the gpkg file
zlist <- unzip(dest, list = TRUE)$Name
gpkg_name <- zlist[grepl("au_inspire\\.gpkg$", zlist, ignore.case = TRUE)][1]
if (is.na(gpkg_name)) stop("au_inspire.gpkg not found inside the zip.")
unzip(dest, files = gpkg_name, exdir = exdir, overwrite = TRUE)

gpkg_path <- list.files(exdir, pattern = "au_inspire\\.gpkg$", recursive = TRUE, full.names = TRUE)[1]
```

``` r
# Inspect layers and read (either a single layer or all)
print(sf::st_layers(gpkg_path))
```

    Driver: GPKG 
    Available layers:
                  layer_name geometry_type features fields              crs_name
    1     administrativeunit Multi Polygon      105     17 ETRS89 / UTM zone 32N
    2 administrativeboundary   Line String        1      8 ETRS89 / UTM zone 32N

``` r
# Read first layer:
au_inspire <- sf::st_read(gpkg_path, layer = sf::st_layers(gpkg_path)$name[1], quiet = TRUE)

# Quick check
print(au_inspire)
```

    Simple feature collection with 105 features and 17 fields
    Geometry type: MULTIPOLYGON
    Dimension:     XY
    Bounding box:  xmin: 441504.5 ymin: 6049783 xmax: 893021.8 ymax: 6402308
    Projected CRS: ETRS89 / UTM zone 32N
    First 10 features:
       nationalcode nationallevel inspireid nationallevelname beginlifespanversion
    1          0187      3rdOrder    389120           Kommune  2025-05-14 10:14:50
    2          0147      3rdOrder    389104           Kommune  2024-01-16 13:52:12
    3          0175      3rdOrder    389116           Kommune  2024-12-11 12:46:07
    4          0161      3rdOrder    389110           Kommune  2025-05-14 10:53:56
    5          0153      3rdOrder    389106           Kommune  2023-12-04 14:58:09
    6          0159      3rdOrder    389109           Kommune  2025-05-14 10:14:50
    7          0165      3rdOrder    389112           Kommune  2025-05-14 10:14:50
    8          0163      3rdOrder    389111           Kommune  2025-05-14 10:14:50
    9          0183      3rdOrder    389118           Kommune  2024-10-03 16:19:16
    10         0167      3rdOrder    389113           Kommune  2024-10-03 15:21:57
       endlifespanversion country name_gn_language name_gn_nativeness
    1                <NA>      DK              dan            endonym
    2                <NA>      DK              dan            endonym
    3                <NA>      DK              dan            endonym
    4                <NA>      DK              dan            endonym
    5                <NA>      DK              dan            endonym
    6                <NA>      DK              dan            endonym
    7                <NA>      DK              dan            endonym
    8                <NA>      DK              dan            endonym
    9                <NA>      DK              dan            endonym
    10               <NA>      DK              dan            endonym
       name_gn_namestatus name_gn_sourceofname name_gn_pronunciation
    1            official                 <NA>                  <NA>
    2            official                 <NA>                  <NA>
    3            official                 <NA>                  <NA>
    4            official                 <NA>                  <NA>
    5            official                 <NA>                  <NA>
    6            official                 <NA>                  <NA>
    7            official                 <NA>                  <NA>
    8            official                 <NA>                  <NA>
    9            official                 <NA>                  <NA>
    10           official                 <NA>                  <NA>
       name_gn_spell_spellofna_text name_gn_spell_spellofna_script
    1                    Vallensbæk                           Latn
    2                 Frederiksberg                           Latn
    3                       Rødovre                           Latn
    4                      Glostrup                           Latn
    5                       Brøndby                           Latn
    6                      Gladsaxe                           Latn
    7                   Albertslund                           Latn
    8                        Herlev                           Latn
    9                         Ishøj                           Latn
    10                     Hvidovre                           Latn
       residenceofauthority upperlevelunit boundary                       geometry
    1                  <NA>         389099     <NA> MULTIPOLYGON (((711858.7 61...
    2                  <NA>         389099     <NA> MULTIPOLYGON (((722290.8 61...
    3                  <NA>         389099     <NA> MULTIPOLYGON (((716853.6 61...
    4                  <NA>         389099     <NA> MULTIPOLYGON (((714756 6178...
    5                  <NA>         389099     <NA> MULTIPOLYGON (((716491.8 61...
    6                  <NA>         389099     <NA> MULTIPOLYGON (((718105.8 61...
    7                  <NA>         389099     <NA> MULTIPOLYGON (((711377.3 61...
    8                  <NA>         389099     <NA> MULTIPOLYGON (((713601.5 61...
    9                  <NA>         389099     <NA> MULTIPOLYGON (((710750.9 61...
    10                 <NA>         389099     <NA> MULTIPOLYGON (((718723.7 61...

``` r
plot(au_inspire["geometry"])
```

![](greenlandic-diaspora_files/figure-commonmark/unnamed-chunk-8-1.png)

![](images/paste-4.png)

### Greenland

It took me a bit of hunting but I was able to find a GPKG file based on
the OpenStreetMap for
[Greenland](https://data.humdata.org/dataset/kontur-boundaries-greenland)
over at <https://data.humdata.org/>.

``` r
# URLs and paths
#url <- "https://geodata-eu-central-1-kontur-public.s3.amazonaws.com/kontur_datasets/kontur_topology_boundaries_GL_20230628.gpkg.gz"
url <- "https://geodata-eu-central-1-kontur-public.s3.amazonaws.com/kontur_datasets/kontur_boundaries_GL_20230628.gpkg.gz"

dir.create("data", showWarnings = FALSE)
dest_gz <- file.path("data", basename(url))                 # data/kontur_topology_boundaries_GL_20230628.gpkg.gz
gpkg_file <- sub("\\.gz$", "", dest_gz)                     # data/kontur_topology_boundaries_GL_20230628.gpkg

# Download (binary)
if (!file.exists(dest_gz)) {
  message("Downloading: ", basename(dest_gz))
  utils::download.file(url, destfile = dest_gz, mode = "wb", quiet = FALSE)
} else {
  message("Found existing: ", dest_gz)
}
```

    Found existing: data/kontur_boundaries_GL_20230628.gpkg.gz

``` r
# Decompress (try R.utils first, fallback to system gunzip
if (!file.exists(gpkg_file)) {
  if (requireNamespace("R.utils", quietly = TRUE)) {
    message("Decompressing with R.utils::gunzip() ...")
    R.utils::gunzip(dest_gz, destname = gpkg_file, overwrite = TRUE, remove = FALSE)
  } else {
    message("R.utils not available; attempting system 'gunzip' ...")
    cmd <- sprintf("gunzip -c %s > %s", shQuote(dest_gz), shQuote(gpkg_file))
    ret <- system(cmd, ignore.stdout = TRUE, ignore.stderr = TRUE)
    if (ret != 0) stop("System gunzip failed; please install R.utils or gunzip.")
  }
} else {
  message("Found existing decompressed file: ", gpkg_file)
}
```

    Found existing decompressed file: data/kontur_boundaries_GL_20230628.gpkg

``` r
# Inspect layers and read
message("Inspecting layers in: ", gpkg_file)
```

    Inspecting layers in: data/kontur_boundaries_GL_20230628.gpkg

``` r
print(sf::st_layers(gpkg_file))
```

    Driver: GPKG 
    Available layers:
      layer_name geometry_type features fields crs_name
    1 boundaries                     17      6   WGS 84

``` r
# Read a single layer
layers <- sf::st_layers(gpkg_file)$name
if (length(layers) == 0) stop("No layers found in the GeoPackage.")
layer_to_read <- layers[1]       # or set explicitly
message("Reading layer: ", layer_to_read)
```

    Reading layer: boundaries

``` r
kontur_gl <- sf::st_read(gpkg_file, layer = layer_to_read, quiet = FALSE)
```

    Reading layer `boundaries' from data source 
      `/home/ahmet/Desktop/tidytuesday/2026/wk01/data/kontur_boundaries_GL_20230628.gpkg' 
      using driver `GPKG'
    Simple feature collection with 17 features and 6 fields
    Geometry type: MULTIPOLYGON
    Dimension:     XY
    Bounding box:  xmin: -74.12504 ymin: 59.51539 xmax: -10.02888 ymax: 83.87517
    Geodetic CRS:  WGS 84

``` r
if (!"geom" %in% names(kontur_gl)) stop("No 'geom' column found in the layer.")

# Check geometry types
geom_types <- unique(as.character(sf::st_geometry_type(kontur_gl)))
message("Geometry types found: ", paste(geom_types, collapse = ", "))
```

    Geometry types found: MULTIPOLYGON

``` r
# If LINESTRING present, cast to MULTILINESTRING for uniformity (safe no-op if already MULTILINESTRING)
if ("LINESTRING" %in% geom_types && !"MULTILINESTRING" %in% geom_types) {
  kontur_gl <- sf::st_cast(kontur_gl, "MULTILINESTRING")
  message("Casted LINESTRING -> MULTILINESTRING for consistent plotting.")
}

# Filter for only municipalities
#kontur_gl <- kontur_gl |> filter(osm_admin_level==8)

# Only include municipalities for Greenland
geo_mun <- c(
    "Avannaata", "Kujalleq", "Qeqertalik", "Qeqqata", "Sermersooq",
    "Kalaallit Nunaat")   #And also the country boundaries to encompass the national park in the northwest,
kontur_gl <- kontur_gl %>% filter((.data[['name']] %in% geo_mun))

# GGPlot
ggplot(kontur_gl) +
  geom_sf(color = "steelblue", size = 0.25) +
  theme_minimal() +
  labs(title = "Kontur Greenland — Boundaries (geom)")
```

![](greenlandic-diaspora_files/figure-commonmark/unnamed-chunk-10-1.png)

## Putting it all together

### Two Maps into One

Let’s start by plotting the municipalities for Greenland and Denmark
next to each other.

``` r
# Read files (adjust paths if needed)
dk_geo <- st_read("data/au_inspire/au_inspire.gpkg")
```

    Multiple layers are present in data source /home/ahmet/Desktop/tidytuesday/2026/wk01/data/au_inspire/au_inspire.gpkg, reading layer `administrativeunit'.
    Use `st_layers' to list all layer names and their type in a data source.
    Set the `layer' argument in `st_read' to read a particular layer.

    Warning in CPL_read_ogr(dsn, layer, query, as.character(options), quiet, :
    automatically selected the first layer in a data source containing more than
    one.

    Reading layer `administrativeunit' from data source 
      `/home/ahmet/Desktop/tidytuesday/2026/wk01/data/au_inspire/au_inspire.gpkg' 
      using driver `GPKG'
    Simple feature collection with 105 features and 17 fields
    Geometry type: MULTIPOLYGON
    Dimension:     XY
    Bounding box:  xmin: 441504.5 ymin: 6049783 xmax: 893021.8 ymax: 6402308
    Projected CRS: ETRS89 / UTM zone 32N

``` r
gl_geo <- st_read("data/kontur_boundaries_GL_20230628.gpkg")
```

    Reading layer `boundaries' from data source 
      `/home/ahmet/Desktop/tidytuesday/2026/wk01/data/kontur_boundaries_GL_20230628.gpkg' 
      using driver `GPKG'
    Simple feature collection with 17 features and 6 fields
    Geometry type: MULTIPOLYGON
    Dimension:     XY
    Bounding box:  xmin: -74.12504 ymin: 59.51539 xmax: -10.02888 ymax: 83.87517
    Geodetic CRS:  WGS 84

``` r
# Only include municipalities for Greenland
geo_mun <- c(
    "Avannaata", "Kujalleq", "Qeqertalik", "Qeqqata", "Sermersooq",
    "Kalaallit Nunaat")   #And also the country boundaries to encompass the national park in the northwest,
gl_geo <- gl_geo %>% filter((.data[['name']] %in% geo_mun))

# Transform to common CRS
crs_common <- st_crs(gl_geo) 
dk_geo <- st_transform(dk_geo, crs_common)

# Simple maps
p1 <- ggplot() +
  geom_sf(data = gl_geo, fill = NA, color = "black") +
  theme_void() +
  ggtitle("Greenland")

p2 <- ggplot() +
  geom_sf(data = dk_geo, fill = NA, color = "black") +
  theme_void() +
  ggtitle("Denmark")


# Insert spacer to increase gap; adjust middle width to change gap size
combined <- p1 + plot_spacer() + p2 + plot_layout(ncol = 3, widths = c(1, 0.18, 1))

# Save
combined
```

![](greenlandic-diaspora_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
ggsave("GL_DK_Pop_Map.png", combined, width = 13, height = 6, dpi = 300)
```

### Painting the map with information

It’s a start. Next comes the most satisfying step of overlaying the
Greenlandic population tables on to the map.

``` r
# --- Merge population tables into spatial objects ---
# Helper: normalize names for robust joins
library(stringr)
library(stringi)

# Fix common mojibake/encoding errors (e.g. "DragÃ¸r" -> "Dragør") by trying a
# few likely re-encodings and choosing the best candidate. This version is vectorized
# so it can be safely used inside dplyr::mutate.
fix_encoding <- function(x){
  x_char <- as.character(x)
  vapply(x_char, function(xx){
    if(is.na(xx) || xx == "") return(NA_character_)
    candidates <- unique(c(
      xx,
      tryCatch(stringi::stri_encode(xx, from = "latin1", to = "UTF-8"), error = function(e) NA_character_),
      tryCatch(stringi::stri_encode(xx, from = "cp1252", to = "UTF-8"), error = function(e) NA_character_),
      tryCatch(iconv(xx, from = "latin1", to = "UTF-8"), error = function(e) NA_character_),
      tryCatch(iconv(xx, from = "cp1252", to = "UTF-8"), error = function(e) NA_character_)
    ))
    # Score candidates: prefer no replacement characters and more alphabetic characters
    score <- sapply(candidates, function(s){
      if(is.na(s)) return(-Inf)
      # Penalize Unicode replacement char '\\uFFFD'
      penalty <- stringr::str_count(s, "\\uFFFD") * -10
      letters <- stringr::str_count(s, "[A-Za-z\\p{L}]")
      penalty + letters
    })
    best <- candidates[[which.max(score)]]
    if(is.na(best) || best == "") NA_character_ else best
  }, FUN.VALUE = character(1), USE.NAMES = FALSE)
}

clean_name <- function(x){
  x <- as.character(x)
  x <- fix_encoding(x)
  x <- stringi::stri_trans_general(x, "Latin-ASCII") # remove accents
  x <- tolower(x)
  x <- str_replace_all(x, regex("\\b(kommune|kommunia|kommuneqarfik|byen|by)\\b", ignore_case = TRUE), "")
  x <- str_replace_all(x, "[^a-z0-9 ]", "")
  str_squish(x)
}

# Transliteration that handles Danish special letters and common mojibake variants
transliterate_dk <- function(x){
  x <- as.character(x)
  # attempt to fix encoding first (idempotent)
  x <- fix_encoding(x)
  # common mojibake variants that appear in PX tables
  mojibake_map <- c(
    "Ã¸" = "ø", "Ã˜" = "Ø",
    "Ã¦" = "æ", "Ã†" = "Æ",
    "Ã¥" = "å", "Ã…" = "Å",
    "ÃƒÂ¸" = "ø", "ÃƒÂ¦" = "æ", "ÃƒÂ¥" = "å"
  )
  x <- stringr::str_replace_all(x, mojibake_map)
  # transliterate Danish letters to ASCII equivalents
  trans_map <- c("æ" = "ae", "ø" = "oe", "å" = "aa", "Æ" = "Ae", "Ø" = "Oe", "Å" = "Aa")
  x <- stringr::str_replace_all(x, trans_map)
  x
} 
```

``` r
# Greenland
# Normalize names and aggregate across municipalities WITHOUT using the time variable
# (the data may contain multiple time slices; per request we ignore 'time')
gl_geo <- gl_geo %>% mutate(muni_clean = clean_name(.data[['name']]))
gl_mun_pop <- gl_mun_pop %>% mutate(muni_clean = clean_name(as.character(municipality)))
# Aggregate by municipality and pick the maximum observed value as a conservative single value
# (this avoids referencing 'time' and ensures one row per muni)
gl_mun_pop_unique <- gl_mun_pop %>% group_by(muni_clean) %>% summarize(value = max(value, na.rm = TRUE), .groups = "drop")

# Join the aggregated table
# Use left_join so unmatched geometries remain for plotting (they'll show NA)
gl_geo_pop <- left_join(gl_geo, gl_mun_pop_unique, by = "muni_clean")
message("GL matches (aggregated): ", sum(!is.na(gl_geo_pop$value)), " / ", nrow(gl_geo_pop))
```

    GL matches (aggregated): 5 / 6

``` r
if(any(is.na(gl_geo_pop$value))) message("Unmatched GL munis (sample): ", paste(head(unique(gl_geo_pop$name[is.na(gl_geo_pop$value)]), 10), collapse = ", "))
```

    Unmatched GL munis (sample): Kalaallit Nunaat

``` r
# Denmark / DK population (clean & join)

# Should have been straightforward, but character encoding differences between Danish Data Supply and Statsbank Greenland turned this into a nightmare when handling the Danish characters å,ø,æ

# This was perhaps the single part of my code that was the most frustrating to figure out.


# ignore time, that variable is relevant only for data integrity and timelines
# Clean names and pick the DK municipality so the DK side mirrors Greenland
# (apply the same simple aggregation pattern as for Greenland: translit -> clean -> aggregate -> join)
# Apply transliteration first so Danish letters (æ/ø/å) are converted the same way as in the population table
dk_geo <- dk_geo %>% mutate(muni_clean = clean_name(transliterate_dk(fix_encoding(name_gn_spell_spellofna_text)))) # this column holds DK municipality names

dk_mun_pop <- dk_mun_pop %>% mutate(muni_clean = clean_name(transliterate_dk(as.character(municipality))))

# Attempt to fix a few known outliers that don't correspond to DK municipalities directly
# e.g. Christiansø (part of Bornholm) should be mapped to 'bornholm'
pop_munis <- unique(dk_mun_pop$muni_clean)
geo_munis <- unique(dk_geo$muni_clean)
unmatched_pop <- setdiff(pop_munis, geo_munis)
if(length(unmatched_pop) > 0){
  message("Unmatched DK pop munis (initial): ", paste(head(unmatched_pop, 20), collapse = ", "))
  # manual corrections mapping (keys are names in dk_mun_pop$muni_clean)
  manual_map <- c(
    christiansoe = "bornholm",
    `afaeaa roe` = 'aeroe'
  )
  to_apply <- intersect(names(manual_map), unmatched_pop)
  if(length(to_apply) > 0){
    dk_mun_pop <- dk_mun_pop %>%
      mutate(muni_clean = dplyr::recode(muni_clean, !!!manual_map))
    message("Applied manual DK fixes: ", paste(to_apply, collapse = ", "))
    # recompute unmatched list
    pop_munis <- unique(dk_mun_pop$muni_clean)
    unmatched_pop <- setdiff(pop_munis, geo_munis)
  }
  # Try fuzzy mapping for remaining unmatched names (if package available)
  if(length(unmatched_pop) > 0){
    if(requireNamespace("stringdist", quietly = TRUE)){
      for(u in unique(unmatched_pop)){
        dists <- stringdist::stringdist(u, geo_munis, method = "jw")
        idx <- which.min(dists)
        if(length(idx) && dists[idx] < 0.18){
          new_key <- geo_munis[idx]
          dk_mun_pop$muni_clean[dk_mun_pop$muni_clean == u] <- new_key
          message(sprintf("Fuzzy mapped: %s -> %s (d=%.3f)", u, new_key, dists[idx]))
        }
      }
    } else {
      message("Install 'stringdist' for fuzzy mapping suggestions (optional).")
    }
  }
}
```

    Unmatched DK pop munis (initial): koebenhavns omegn, nordsjaelland, bornholm i alt, afaeaeoestsjaelland, vest og sydsjaelland, fyn, afaeaa roe, sydjylland, afaeaeoestjylland, vestjylland, nordjylland

    Applied manual DK fixes: afaeaa roe

    Install 'stringdist' for fuzzy mapping suggestions (optional).

``` r
# Aggregate after corrections
 dk_mun_pop_unique <- dk_mun_pop %>% group_by(muni_clean) %>% summarize(value = max(value, na.rm = TRUE), .groups = "drop")

# Exact left join on cleaned names
# Use left_join so unmatched geometries remain for plotting (they'll show NA)
dk_geo_pop <- left_join(dk_geo, dk_mun_pop_unique, by = "muni_clean")
message("DK matches (aggregated): ", sum(!is.na(dk_geo_pop$value)), " / ", nrow(dk_geo_pop))
```

    DK matches (aggregated): 99 / 105

``` r
if(any(is.na(dk_geo_pop$value))) message("Unmatched DK munis (sample): ", paste(head(unique(dk_geo_pop$muni_clean[is.na(dk_geo_pop$value)]), 20), collapse = ", "))
```

    Unmatched DK munis (sample): christiansoe, region hovedstaden, region nordjylland, region midtjylland, region sjaelland, region syddanmark

``` r
# Keep unmatched DK rows (we'll show them in neutral grey via scale na.value rather than filtering them out)
# dk_geo_pop <- dk_geo_pop |> filter(!is.na(value))

# Due to GPKG shenanigans, we will only filter the municipalities out of the dk_geo_pop object so it renders correctly in ggplot2
dk_geo_pop_filtered <- dk_geo_pop %>% filter(as.character(nationallevelname) == "Kommune")
```

``` r
# Using consistent scale for both panels and provide a light grey for NA values
shared_fill_scale <- scale_fill_gradientn(
  # --- COLORS ---
  colors = colorRampPalette(c(COLOR_gradient_low, COLOR_gradient_high))(200),
  
  # --- TRANSFORM ---
  # sqrt handles the Zeros and spreads out the lower numbers (Denmark)
  trans = "sqrt", 
  
  # --- LIMITS ---
  # Hard-coded to 25k
  limits = c(0, 25000), 
  
  # --- LEGEND LABELS ---
  breaks = c(0, 1000, 5000, 10000, 25000),
  labels = scales::comma,
  #name = "Greenlanders"
)
```

``` r
p1 <- ggplot() +
  geom_sf(data = gl_geo_pop, aes(fill = value), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE) +
  theme_void() +
  ggtitle("Greenland")


#dk_geo_pop_filtered['value'] <- 9001

p2 <- ggplot() +
  geom_sf(data = dk_geo_pop_filtered, aes(fill = value), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE) +
  theme_void() +
  theme(legend.position = "none") +
  ggtitle("Denmark")

# Create a transparent spacer explicitly
p_spacer <- plot_spacer() + theme_void()

# Insert spacer to increase gap; adjust middle width to change gap size
combined <- (p1 + p_spacer + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.18, 1),
    guides = "collect"  # <--- This forces them to merge into one legend
  ) +
  plot_annotation(theme = theme(
    # Your transparent theme settings...
    plot.background = element_rect(fill = NA, colour = NA),
    legend.position = "right" # Optional: Explicitly place the single legend
  ))

# Save with an opaque background so common image viewers show the gradient correctly
combined
```

![](greenlandic-diaspora_files/figure-commonmark/unnamed-chunk-16-1.png)

``` r
ggsave("GL_DK_Pop_Map.png", combined, width = 13, height = 6, dpi = 300, bg = "white")
```

That’s more like it!

Reading white on white is a bit hard on the eyes, so I will add a light
blue gradient as our background.

``` r
# Simple maps using the merged objects (population in 'pop' column if available)
# Build a subtle vertical water-gradient background raster (light → slightly darker blue)
bg <- as.raster(colorRampPalette(c("#EAF6FF", "#CFE9F9"))(256))

# Make plot backgrounds transparent so the cowplot background shows through
base_theme_transparent <- theme_void() +
  theme(
    plot.background = element_rect(fill = NA, colour = NA),
    panel.background = element_rect(fill = NA, colour = NA),
    plot.margin = unit(c(0,0,0,0), "cm")
  )

p1 <- ggplot() +
  geom_sf(data = gl_geo_pop, aes(fill = value), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE) +
  base_theme_transparent +
  ggtitle("Greenland")

p2 <- ggplot() +
  geom_sf(data = dk_geo_pop_filtered, aes(fill = value), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE) +
  base_theme_transparent +
  theme(legend.position = "none") +
  ggtitle("Denmark")

# Create a transparent spacer explicitly
p_spacer <- plot_spacer() + base_theme_transparent

# Insert spacer to increase gap; adjust middle width to change gap size
combined <- (p1 + p_spacer + p2) + plot_layout(ncol = 3, widths = c(1, 0.18, 1)) +
  plot_annotation(theme = theme(
    plot.background = element_rect(fill = NA, colour = NA),
    panel.background = element_rect(fill = NA, colour = NA),
    legend.background = element_rect(fill = NA, colour = NA),
    legend.key = element_rect(fill = NA, colour = NA),
    plot.margin = unit(c(0,0,0,0), "cm")
  ))

# Draw the gradient across the whole composition using cowplot
bg_grob <- grid::rasterGrob(bg, width = grid::unit(1, "npc"), height = grid::unit(1, "npc"), interpolate = TRUE)
final_plot <- cowplot::ggdraw() +
  cowplot::draw_grob(bg_grob, 0, 0, 1, 1) +
  cowplot::draw_plot(combined, 0, 0, 1, 1)

# Save with an opaque background so common image viewers show the gradient correctly
final_plot
```

![](greenlandic-diaspora_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
ggsave("GL_DK_Pop_Map.png", final_plot, width = 13, height = 6, dpi = 300, bg = "white")
```

### Text

Okay now we have a much clearer picture of where Greenlanders live.
Unfortunately, unless you are familiar with the geography of Greenland
or Denmark you are unlikely to recognise the regions with high
population density.

So our next step should be to add some text to communicate this
information to the reader.

While I’m at it I will also replace the vague ‘value’ column with one
called ‘Greenlanders’

``` r
gl_geo_pop <- gl_geo_pop |> mutate(Greenlanders=value)

dk_geo_pop_filtered <- dk_geo_pop_filtered |> mutate(Greenlanders=value)
```

The go-to way to add labels to a map is often `geom_sf_label`.

``` r
#Let's start with Greenland
p1 <- ggplot() +

geom_sf(data = gl_geo_pop, aes(fill = Greenlanders), color = "black") + # NOTICE THAT fill = Greenlanders now
shared_fill_scale +
coord_sf(expand = FALSE) +
base_theme_transparent +

geom_sf_label(
    data = gl_geo_pop,
    aes(label = 
        paste0(name, "\n",scales::comma(Greenlanders))), #Region name and population
    size = 5,
    nudge_x = -3,
    label.padding = unit(0.5, "lines"),
    linewidth = 0.2,
    fill = scales::alpha("white", 0.85)
) +
ggtitle("Greenland")

p_spacer <- plot_spacer() + base_theme_transparent

combined <- (p1 + p_spacer + p2) + plot_layout(ncol = 3, widths = c(1, 0.18, 1)) +
  plot_annotation(theme = theme(
    plot.background = element_rect(fill = NA, colour = NA),
    panel.background = element_rect(fill = NA, colour = NA),
    legend.background = element_rect(fill = NA, colour = NA),
    legend.key = element_rect(fill = NA, colour = NA),
    plot.margin = unit(c(0,0,0,0), "cm")
  ))

bg_grob <- grid::rasterGrob(bg, width = grid::unit(1, "npc"), height = grid::unit(1, "npc"), interpolate = TRUE)
final_plot <- cowplot::ggdraw() +
  cowplot::draw_grob(bg_grob, 0, 0, 1, 1) +
  cowplot::draw_plot(combined, 0, 0, 1, 1)
```

    Warning in st_point_on_surface.sfc(sf::st_zm(x)): st_point_on_surface may not
    give correct results for longitude/latitude data

``` r
final_plot
```

![](greenlandic-diaspora_files/figure-commonmark/unnamed-chunk-19-1.png)

``` r
ggsave("GL_DK_Pop_Map.png", final_plot, width = 13, height = 6, dpi = 300, bg = "white")
```

``` r
# And now for Denmark
p2 <- ggplot() +

geom_sf(data = dk_geo_pop_filtered, aes(fill = Greenlanders), color = "black") + # NOTICE THAT fill = Greenlanders now
shared_fill_scale +
coord_sf(expand = FALSE) +
base_theme_transparent +

geom_sf_label(
    data = dk_geo_pop_filtered,
    aes(label = 
        paste0(name_gn_spell_spellofna_text, "\n",scales::comma(Greenlanders))), #Region name and population
    size = 5,
    nudge_x = -3,
    label.padding = unit(0.5, "lines"),
    linewidth = 0.2,
    fill = scales::alpha("white", 0.85)
) +
ggtitle("Denmark")

p_spacer <- plot_spacer() + base_theme_transparent

combined <- (p1 + p_spacer + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.18, 1),
    guides = "collect"  # <--- This forces the legends to merge into one.
  ) +
  plot_annotation(theme = theme(
    plot.background = element_rect(fill = NA, colour = NA),

    legend.justification = "center",
    legend.position = "left",
    legend.direction = "horizontal",
    #legend.title.align = 0.5,
  ))

bg_grob <- grid::rasterGrob(bg, width = grid::unit(1, "npc"), height = grid::unit(1, "npc"), interpolate = TRUE)
final_plot <- cowplot::ggdraw() +
  cowplot::draw_grob(bg_grob, 0, 0, 1, 1) +
  cowplot::draw_plot(combined, 0, 0, 1, 1)
```

    Warning in st_point_on_surface.sfc(sf::st_zm(x)): st_point_on_surface may not
    give correct results for longitude/latitude data
    Warning in st_point_on_surface.sfc(sf::st_zm(x)): st_point_on_surface may not
    give correct results for longitude/latitude data

``` r
final_plot
```

![](greenlandic-diaspora_files/figure-commonmark/unnamed-chunk-20-1.png)

``` r
ggsave("GL_DK_Pop_Map.png", final_plot, width = 13, height = 6, dpi = 300, bg = "white")
```

Okay, that certainly helped but now we have an information overload
problem.

### Emphasis

Starting with Greenland, we should probably only label the most populous
regions. We can then annotate the plot with a ‘Total Population’ to
cover the other regions.

``` r
#head(gl_mun_pop)
gl_total_pop <- gl_mun_pop['value'][[1,1]] # Already computed

#gl_mun_pop |> select(c('value','muni_clean'))  |> top_n(4,wt=value)
# Keep sermersooq, avannaata and qeqqata
gl_selected <- list('Sermersooq', 'Avannaata', 'Qeqqata')
```

``` r
bbox_gl <- st_bbox(gl_geo_pop)

# Create a label dataset with explicit X and Y coordinates
# Filter only the crowded cities
gl_labels <- gl_geo_pop %>%
  filter(name %in% gl_selected) %>% 
  st_centroid() %>%                       # Find the center of each region
  dplyr::mutate(
    X = st_coordinates(.)[,1],            # Extract X coordinate
    Y = st_coordinates(.)[,2]             # Extract Y coordinate
  )
```

    Warning: st_centroid assumes attributes are constant over geometries

``` r
# Plot
p1 <- ggplot() +
  # Main Map Layer
  geom_sf(data = gl_geo_pop, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + #For Total Pop
  base_theme_transparent +
  theme(plot.margin = margin(t = 10, r = 10, b = 50, l = 10)) + #Bottom Margin
  
  # Label Layer (Using standard geom_label_repel with X/Y)
  geom_label_repel( #Use geom_label_repel for bettwe spacing
    data = gl_labels,
    aes(
        x = X, y = Y,
        label = paste0(name, "\n", scales::comma(Greenlanders))
    ),
    size = 6,
    min.segment.length = 0,   # Always draw lines
    box.padding = 0.5,        # Push labels apart
    max.overlaps = Inf,       # Force all labels to show
    fill = scales::alpha("white", 0.85)
  ) +

  # --- NEW: Total Population Label ---
  annotate("label", 
    x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), 
    y = bbox_gl["ymin"], 
    label = paste("Total:", scales::comma(gl_total_pop)),
    vjust = 1,          # Anchors the top of the label to the bottom line
    nudge_y = -30000,   # Pushes it physically down into the new margin space
    size = 6, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9)
  ) +
  ggtitle("Greenland")
```

    Warning in annotate("label", x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# Create a transparent spacer explicitly
p_spacer <- plot_spacer() + base_theme_transparent

combined <- (p1 + p_spacer + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.18, 1),
    guides = "collect"  # <--- This forces the legends to merge into one.
  ) +
  plot_annotation(theme = theme(
    plot.background = element_rect(fill = NA, colour = NA),

    legend.justification = "center",
    legend.position = "left",
    legend.direction = "horizontal",
    #legend.title.align = 0.5,
  ))


# Draw the gradient across the whole composition using cowplot
bg_grob <- grid::rasterGrob(bg, width = grid::unit(1, "npc"), height = grid::unit(1, "npc"), interpolate = TRUE)
final_plot <- cowplot::ggdraw() +
  cowplot::draw_grob(bg_grob, 0, 0, 1, 1) +
  cowplot::draw_plot(combined, 0, 0, 1, 1)
```

    Warning in st_point_on_surface.sfc(sf::st_zm(x)): st_point_on_surface may not
    give correct results for longitude/latitude data

``` r
# Save with an opaque background so common image viewers show the gradient correctly
final_plot
```

![](greenlandic-diaspora_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
ggsave("GL_DK_Pop_Map.png", final_plot, width = 13, height = 6, dpi = 300, bg = "white")
```

``` r
# And now for Denmark


#head(dk_mun_pop)
dk_total_pop <-  (dk_mun_pop %>%
  slice_max(order_by = value, n = 1)|>select(value))[[1]]

# Remove regions which are superregions

# Define the list of regions you want to ignore
regions_to_remove <- c(
  "Danmark", 
  "Byen KÃ¸benhavn", 
  "KÃ¸benhavns omegn", 
  "Nordjylland", 
  "Ã˜stjylland",
  "Ãstjylland",
  "Sydjylland", 
  "Vest- og SydsjÃ¦lland", 
  "Vestjylland", 
  "NordsjÃ¦lland", 
  "Ã˜stsjÃ¦lland", 
  "ÃstsjÃ¦lland",
  "Lolland",
  "Fyn"
)

# Select the Top 5 by Population (VALUE)
top_5_dk <- dk_mun_pop %>%
  filter(!municipality %in% regions_to_remove) %>% 
  slice_max(order_by = value, n = 5) %>%
  pull(muni_clean)

# Select 3 Random municipalities (excluding the Top 5)
set.seed(1111) # Set seed for reproducibility
random_3_dk <- dk_mun_pop %>%
  filter(!municipality %in% regions_to_remove) %>% 
  filter(!municipality %in% top_5_dk) %>% # Remove the ones we already picked
  slice_sample(n = 3) %>%          # Pick 3 random rows
  pull(muni_clean)

# Combine them into your final selection list
#dk_selected <- c(top_5_dk, random_3_dk)
# TOO DENSE just take the top 5
dk_selected <- c(top_5_dk)

# Check the list
print(dk_selected)
```

    [1] "koebenhavn" "aalborg"    "aarhus"     "odense"     "esbjerg"   

``` r
bbox_dk <- st_bbox(dk_geo_pop)

# Create a label dataset with explicit X and Y coordinates
# Filter only the crowded cities
dk_labels <- dk_geo_pop_filtered %>%
  filter(muni_clean %in% dk_selected) %>% 
  st_centroid() %>%                       # Find the center of each region
  dplyr::mutate(
    X = st_coordinates(.)[,1],            # Extract X coordinate
    Y = st_coordinates(.)[,2]             # Extract Y coordinate
  )
```

    Warning: st_centroid assumes attributes are constant over geometries

``` r
# Plot
p2 <- ggplot() +
  # Main Map Layer
  geom_sf(data = dk_geo_pop_filtered, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + #For Total Pop
  base_theme_transparent +
  theme(plot.margin = margin(t = 10, r = 10, b = 50, l = 10)) + #Bottom Margin
  
  # Label Layer (Using standard geom_label_repel with X/Y)
  geom_label_repel( #Use geom_label_repel for bettwe spacing
    data = dk_labels,
    aes(
        x = X, y = Y,
        label = paste0(
            gsub("København", "Copenhagen", name_gn_spell_spellofna_text), #Special Rule for Copenhagen
            "\n",
            scales::comma(Greenlanders))
    ),
    size = 3.5,
    min.segment.length = 0,   # Always draw lines
    box.padding = 0.5,        # Push labels apart
    max.overlaps = Inf,       # Force all labels to show
    fill = scales::alpha("white", 0.85)
  ) +

  # --- NEW: Total Population Label ---
  annotate("label", 
    x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), 
    y = bbox_gl["ymin"], 
    label = paste("Total:", scales::comma(dk_total_pop)),
    vjust = 1,          # Anchors the top of the label to the bottom line
    nudge_y = -30000,   # Pushes it physically down into the new margin space
    size = 6, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9)
  ) +
  ggtitle("Denmark")
```

    Warning in annotate("label", x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# Create a transparent spacer explicitly
p_spacer <- plot_spacer() + base_theme_transparent

combined <- (p1 + p_spacer + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.18, 1),
    guides = "collect"  # <--- This forces the legends to merge into one.
  ) +
  plot_annotation(theme = theme(
    plot.background = element_rect(fill = NA, colour = NA),

    legend.justification = "center",
    legend.position = "left",
    legend.direction = "horizontal",
    #legend.title.align = 0.5,
  ))


# Draw the gradient across the whole composition using cowplot
bg_grob <- grid::rasterGrob(bg, width = grid::unit(1, "npc"), height = grid::unit(1, "npc"), interpolate = TRUE)
final_plot <- cowplot::ggdraw() +
  cowplot::draw_grob(bg_grob, 0, 0, 1, 1) +
  cowplot::draw_plot(combined, 0, 0, 1, 1)

# Save with an opaque background so common image viewers show the gradient correctly
final_plot
```

![](greenlandic-diaspora_files/figure-commonmark/unnamed-chunk-24-1.png)

``` r
ggsave("GL_DK_Pop_Map.png", final_plot, width = 13, height = 6, dpi = 300, bg = "white")
```

Looking good! We can now see both the population centers in Greenland as
well as the Danish cities like Copenhagen, Aalborg and Aarhus which also
host the Greenlandic community.

Another fun fact is that all of Denmark has more Greenlanders than the
2nd most crowded municipality of Greenland (Avannaata).

### Quirk 1: Greenland’s Population Outside the Municipalities

You will notice that there are two grayed out regions outside of the
Greenlandic municipalities. The big area is the [Northeast Greenland
National
Park](https://en.wikipedia.org/wiki/Northeast_Greenland_National_Park),
while the small enclave in Avannata is the
[Pituffik_Space_Base](https://en.wikipedia.org/wiki/Pituffik_Space_Base).

Originally, I considered adding a little label to indicate ‘66 people
live outside of the municipalities’. But by adding a total count at the
bottom we have found an alternative way to represent them in the
picture.

### Quirk 2: Rest of the World

If you recall from above, I mentioned that there i also a Greenlandic
diaspora outside of Greenland and Denmark. So let’s bring also bring
this into the figure.

``` r
rotw_pop
```

    # A tibble: 6 × 2
      `country <- ...` value
      <chr>            <dbl>
    1 USA                352
    2 Norway             293
    3 Faroe Islands      163
    4 Iceland             65
    5 Canada              55
    6 The Netherlands     14

``` r
rotw_pop_total <- rotw_pop |> select(value) |> sum()
```

``` r
# Previous totals were computed above

bbox_gl <- st_bbox(gl_geo_pop)

bbox_dk <- st_bbox(dk_geo_pop_filtered)

# ---  THE "REST OF WORLD" CIRCLE ---
# a polygon to guarantee a perfect circle shape
circle_coords <- data.frame(
  angle = seq(0, 2*pi, length.out = 100)
) %>% mutate(x = cos(angle), y = sin(angle))

p_rotw <- ggplot() +
  # TIGHT LIMITS: Forces the circle to touch the edges of the panel, maximizing size
  coord_fixed(xlim = c(-1, 1), ylim = c(-1, 1)) +
  
  # THE CIRCLE
  geom_polygon(data = circle_coords, aes(x, y), 
               fill = "white", color = "black") +
  
  # THE TEXT
  geom_text(aes(x = 0, y = 0, 
                label = paste0("Rest of World\n\n", scales::comma(rotw_pop_total))),
            fontface = "bold", 
            size = 3.2,       # <--- Slightly smaller for more breathing room
            lineheight = 0.8) + # <--- Tighter lines to save vertical space
  
  theme_void() + 
  base_theme_transparent

# --- GREENLAND (p1) ---
p1 <- ggplot() +
  geom_sf(data = gl_geo_pop, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  theme(plot.margin = margin(t = 10, r = 10, b = 50, l = 10)) + 
  
  geom_label_repel(
    data = gl_labels,
    aes(x = X, y = Y, label = paste0(name, "\n", scales::comma(Greenlanders))),
    size = 6, 
    min.segment.length = 0, 
    box.padding = 0.5,
    max.overlaps = Inf, 
    fill = scales::alpha("white", 0.85)
  ) +
  
  annotate("label", 
    x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), 
    y = bbox_gl["ymin"], 
    label = paste("Total:", scales::comma(gl_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = 6, fontface = "bold", fill = scales::alpha("white", 0.9)
  ) +
  ggtitle("Greenland")
```

    Warning in annotate("label", x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# --- DENMARK (p2) ---
p2 <- ggplot() +
  geom_sf(data = dk_geo_pop_filtered, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  theme(plot.margin = margin(t = 10, r = 10, b = 50, l = 10)) + 

  geom_label_repel(
    data = dk_labels,
    aes(
        x = X, y = Y,
        label = paste0(
            gsub("København", "Copenhagen", name_gn_spell_spellofna_text), 
            "\n", 
            scales::comma(Greenlanders)
        )
    ),
    size = 3.5, 
    min.segment.length = 0, 
    box.padding = 0.6,   # Robust padding to prevent overlap
    point.padding = 0.3, 
    max.overlaps = Inf, 
    fill = scales::alpha("white", 0.85)
  ) +

  annotate("label", 
    x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), 
    y = bbox_dk["ymin"], 
    label = paste("Total:", scales::comma(dk_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = 6, fontface = "bold", fill = scales::alpha("white", 0.9)
  ) +
  ggtitle("Denmark")
```

    Warning in annotate("label", x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# --- COMBINE ---
combined <- (p1 + p_rotw + p2) + 
  plot_layout(
    ncol = 3, 
    # INCREASED MIDDLE WIDTH: This makes the circle physically bigger
    widths = c(1, 0.4, 1), 
    guides = "collect"
  ) +
  plot_annotation(theme = theme(
    plot.background = element_rect(fill = NA, colour = NA),
    legend.justification = "center",
    legend.position = "left",
    legend.direction = "horizontal"
  ))

# --- 6. OUTPUT ---
bg_grob <- grid::rasterGrob(bg, width = grid::unit(1, "npc"), height = grid::unit(1, "npc"), interpolate = TRUE)

final_plot <- cowplot::ggdraw() +
  cowplot::draw_grob(bg_grob, 0, 0, 1, 1) +
  cowplot::draw_plot(combined, 0, 0, 1, 1)

final_plot
```

![](greenlandic-diaspora_files/figure-commonmark/unnamed-chunk-26-1.png)

## Finishing Touches

Now it’s time to touch up on fonts, legends and adjust the spacing.

``` r
# --- FONT & STYLE CONFIGURATION ---
# Change these values to tweak the entire plot at once
FONT_FAMILY <- "Commissioner"      # Options: "sans", "serif", "mono"
MAIN_TITLE_SIZE <- 60       # Top title
SUBTITLE_SIZE <- 48         # Subtitle explanation
COUNTRY_TITLE_SIZE <- 30    # "Greenland" / "Denmark"
LABEL_SIZE_CITY <- 10        # Map labels (Avannaata, etc.)
LABEL_SIZE_TOTAL <- 12     # "Total: X" labels
LABEL_SIZE_ROTW <- 10      # "Rest of World" text inside circle

# --- Legend ---
shared_fill_scale <- scale_fill_gradientn(
  colors = colorRampPalette(c(COLOR_gradient_low, COLOR_gradient_high))(200),
  trans = "sqrt",
  limits = c(0, 25000),
  breaks = c(0, 1000, 5000, 10000, 25000),
  labels = scales::comma,
  na.value = "#e0e0e0",
  name = "Greenlanders",
  
  guide = guide_colorbar(
    direction = "horizontal",
    title.position = "top",
    title.hjust = 0.5,
    barwidth = 15, 
    barheight = 1.0, 
   
    label.theme = element_text(size = 20, family = FONT_FAMILY), 
    title.theme = element_text(size = 30, family = FONT_FAMILY, face = "bold")
  )
)

# --- PREPARATION ---
#gl_total_pop <- sum(gl_geo_pop$Greenlanders, na.rm = TRUE)
bbox_gl <- st_bbox(gl_geo_pop)
#dk_total_pop <- sum(dk_geo_pop_filtered$Greenlanders, na.rm = TRUE)
bbox_dk <- st_bbox(dk_geo_pop_filtered)
global_pop_total = rotw_pop_total + dk_total_pop + gl_total_pop

# --- REST OF WORLD CIRCLE ---
circle_coords <- data.frame(angle = seq(0, 2*pi, length.out = 100)) %>% 
  mutate(x = cos(angle), y = sin(angle))

p_rotw <- ggplot() +
  coord_fixed(xlim = c(-1, 1), ylim = c(-1, 1)) +
  geom_polygon(data = circle_coords, aes(x, y), fill = "white", color = "black") +
  geom_text(aes(x = 0, y = 0, 
                label = paste0("Rest of World", "\n", scales::comma(rotw_pop_total))),
            fontface = "bold", 
            family = FONT_FAMILY,     # <--- Apply Font
            size = LABEL_SIZE_ROTW,   # <--- Apply Size
            lineheight = 0.25) +
  theme_void() + 
  base_theme_transparent

# --- GREENLAND (p1) ---
p1 <- ggplot() +
  geom_sf(data = gl_geo_pop, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 
  
  geom_label_repel(
    data = gl_labels,
    # trimws() removes any accidental spaces around the name
    aes(x = X, y = Y, label = paste0(
        trimws(name),
        "\n", 
        scales::comma(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25, 
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, 
    box.padding = 0.5,
    max.overlaps = Inf, 
    fill = scales::alpha("white", 0.85)
  ) +
  
  annotate("label", 
    x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), 
    y = bbox_gl["ymin"], 
    label = paste("Total:", scales::comma(gl_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines") 
  ) +
  ggtitle("Greenland")
```

    Warning in annotate("label", x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# --- DENMARK (p2) ---
p2 <- ggplot() +
  geom_sf(data = dk_geo_pop_filtered, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 

  geom_label_repel(
    data = dk_labels,
    aes(x = X, y = Y,
        label = paste0(gsub("København", "Copenhagen", trimws(name_gn_spell_spellofna_text)), 
                       '\n',
                        scales::comma(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25,
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, box.padding = 0.6,
    point.padding = 0.3, max.overlaps = Inf, fill = scales::alpha("white", 0.85)
  ) +

  annotate("label", 
    x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), 
    y = bbox_dk["ymin"], 
    label = paste("Total:", scales::comma(dk_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines")
  ) +
  ggtitle("Denmark")
```

    Warning in annotate("label", x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# --- COMBINE ---
combined <- (p1 + p_rotw + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.35, 1), 
    guides = "collect"
  ) +
  plot_annotation(
    title = "The Greenlandic Diaspora",
    subtitle = paste("Population Distribution of", scales::comma(global_pop_total), "Greenlanders (2025)."),
    
    theme = theme(
      # Global Background
      plot.background = element_rect(fill = "#e0f3f8", colour = NA),
      
      # Main Title Fonts
      plot.title = element_text(family = FONT_FAMILY, size = MAIN_TITLE_SIZE, 
                                face = "bold", hjust = 0.5, margin = margin(t=10, b=5)),
      
      # Subtitle Fonts
      plot.subtitle = element_text(family = FONT_FAMILY, size = SUBTITLE_SIZE, 
                                   hjust = 0.5, margin = margin(b = 10)),
      
      legend.position = "bottom",
      legend.justification = "center",
      legend.direction = "horizontal",
      legend.text = element_text(family = FONT_FAMILY, size = 18),
      legend.title = element_text(family = FONT_FAMILY, size = 20, face = "bold"),
      legend.box.margin = margin(t = 20, b = 10),
      legend.background = element_rect(fill = NA, colour = NA)
    )
  )

# --- SAVE ---
ggsave("GL_DK_Pop_Map_Final.png", combined, width = 8, height = 5, dpi = 300)
```

![](images/paste-6.png)

Scales for Denmark and Greenland using ggspatial

``` r
# --- GREENLAND (p1) ---
p1 <- ggplot() +
  geom_sf(data = gl_geo_pop, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 
  
  geom_label_repel(
    data = gl_labels,
    # trimws() removes any accidental spaces around the name
    aes(x = X, y = Y, label = paste0(
        trimws(name),
        "\n", 
        scales::comma(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25, 
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, 
    box.padding = 0.5,
    max.overlaps = Inf, 
    fill = scales::alpha("white", 0.85)
  ) +
  
  annotate("label", 
    x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), 
    y = bbox_gl["ymin"], 
    label = paste("Total:", scales::comma(gl_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines") 
  ) +
  annotation_scale(
    location = "br",         
    width_hint = 0.3,          
    style = "bar", 
    height = unit(0.2, "cm"), 
    bar_cols = c("black", "white"), 
    text_family = FONT_FAMILY,
    text_cex = 2.0,            
    pad_x = unit(0.5, "cm"),   
    pad_y = unit(0.5, "cm")    
  ) +
  ggtitle("Greenland")
```

    Warning in annotate("label", x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# --- DENMARK (p2) ---
p2 <- ggplot() +
  geom_sf(data = dk_geo_pop_filtered, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 

  geom_label_repel(
    data = dk_labels,
    aes(x = X, y = Y,
        label = paste0(gsub("København", "Copenhagen", trimws(name_gn_spell_spellofna_text)), 
                       '\n',
                        scales::comma(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25,
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, box.padding = 0.6,
    point.padding = 0.3, max.overlaps = Inf, fill = scales::alpha("white", 0.85)
  ) +

  annotate("label", 
    x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), 
    y = bbox_dk["ymin"], 
    label = paste("Total:", scales::comma(dk_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines")
  ) +
  annotation_scale(
    location = "br",         
    width_hint = 0.3,          
    style = "bar", 
    height = unit(0.2, "cm"), 
    bar_cols = c("black", "white"), 
    text_family = FONT_FAMILY,
    text_cex = 2.0,            
    pad_x = unit(0.5, "cm"),   
    pad_y = unit(0.5, "cm")    
  ) +
  ggtitle("Denmark")
```

    Warning in annotate("label", x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# --- COMBINE ---
combined <- (p1 + p_rotw + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.35, 1), 
    guides = "collect"
  ) +
  plot_annotation(
    title = "The Greenlandic Diaspora",
    subtitle = paste("Population Distribution of", scales::comma(global_pop_total), "Greenlanders (2025)."),
    
    theme = theme(
      # Global Background
      plot.background = element_rect(fill = "#e0f3f8", colour = NA),
      
      # Main Title Fonts
      plot.title = element_text(family = FONT_FAMILY, size = MAIN_TITLE_SIZE, 
                                face = "bold", hjust = 0.5, margin = margin(t=10, b=5)),
      
      # Subtitle Fonts
      plot.subtitle = element_text(family = FONT_FAMILY, size = SUBTITLE_SIZE, 
                                   hjust = 0.5, margin = margin(b = 10)),
      
      legend.position = "bottom",
      legend.justification = "center",
      legend.direction = "horizontal",
      legend.text = element_text(family = FONT_FAMILY, size = 18),
      legend.title = element_text(family = FONT_FAMILY, size = 20, face = "bold"),
      legend.box.margin = margin(t = 20, b = 10),
      legend.background = element_rect(fill = NA, colour = NA)
    )
  )

# --- SAVE ---
ggsave("GL_DK_Pop_Map_Final.png", combined, width = 8, height = 5, dpi = 300)
```

    Scale on map varies by more than 10%, scale bar may be inaccurate

![](images/paste-7.png)

Finally, we’ll add a tidy tuesday label, Data Sources, my name and a
link to the code.

``` r
# --- NEW: GENERATE QR CODE PLOT ---
# Replace this URL with your actual source code link
SOURCE_CODE_URL <- "https://github.com/madprogramer/tidytuesday/tree/main/2026/wk01"

# Generate the QR matrix
qr_matrix <- qrcode::qr_code(SOURCE_CODE_URL)

# Convert matrix to data frame for ggplot
# (We reverse Y to ensure it plots right-side up)
qr_df <- expand.grid(x = 1:nrow(qr_matrix), y = ncol(qr_matrix):1)
qr_df$val <- as.vector(qr_matrix)

# Create the QR ggplot object
p_qr <- ggplot(qr_df, aes(x, y, fill = val)) +
  geom_tile() +
  scale_fill_manual(values = c("TRUE" = "black", "FALSE" = "white")) +
  coord_fixed() +
  theme_void() +
  theme(legend.position = "none",
        plot.background = element_rect(fill = "white", color = "white")) # White border
```

``` r
# --- COMBINE WITH CAPTION & QR ---
combined <- (p1 + p_rotw + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.35, 1), 
    guides = "collect"
  ) +
  plot_annotation(
    title = "The Greenlandic Diaspora",
    subtitle = paste("Population Distribution of", scales::comma(global_pop_total), "Greenlanders (2025)."),
    
    # --- FOOTER CAPTION ---
    caption = "By Ahmet Akkoç | TidyTuesday 2026-01-06 \nData Sources: Statsbank Greenland (2023, 2025), Dataforsyningen (2024), The Humanitarian Data Exchange (2023), Wikipedia (2026)\nScan QR Code for source code!",
    
    theme = theme(
      plot.background = element_rect(fill = "#e0f3f8", colour = NA),
      
      # Main Titles
      plot.title = element_text(family = FONT_FAMILY, size = MAIN_TITLE_SIZE, 
                                face = "bold", hjust = 0.5, margin = margin(t=10, b=5)),
      plot.subtitle = element_text(family = FONT_FAMILY, size = SUBTITLE_SIZE, 
                                   hjust = 0.5, margin = margin(b = 10)),
      
      # --- CAPTION STYLING ---
      plot.caption = element_text(family = FONT_FAMILY, size = 25, 
                                  lineheight=0.25,
                                  color = "#000000", hjust = 0.5, margin = margin(t = 20)),
      
      # Legend
      legend.position = "bottom",
      legend.justification = "center",
      legend.direction = "horizontal",
      legend.text = element_text(family = FONT_FAMILY, size = 40),
      legend.title = element_text(family = FONT_FAMILY, size = 50, face = "bold"),
      legend.box.margin = margin(t = 20, b = 10),
      legend.background = element_rect(fill = NA, colour = NA)
    )
  )

# --- ADD QR CODE TO CORNER ---
final_with_qr <- combined + 
  inset_element(p_qr, 
                left = 0.89,  
                bottom = 0.01,
                right = 0.99,  
                top = 0.11,  
                align_to = 'full')

# --- SAVE ---
ggsave("GL_DK_Pop_Map_Final.png", final_with_qr, width = 8, height = 5.5, dpi = 300)
```

    Scale on map varies by more than 10%, scale bar may be inaccurate

![](images/paste-8.png)

And with that we are all done.

I hope you will walk away having learned a thing or two about the
Greenlandic community, how to plot maps in R.

See you next Tidy Tuesday ( provided I can commit :) )

> Final Disclaimer: Did I use AI to make this blog? Yes. If that is an
> ethical deal breaker for my reader I suggest you close the page
> immediately.
>
> More specifically I use ChatGPT (version updating over time) to hunt
> down datasets and maps that are usually difficult to find by web
> search alone. Government websites can be buried over time and
> for-profits tend to paywall resources eventually. I suspect hunting
> for maps is one of the reasons why resources like
> <https://www.mapchart.net/> are so popular.
>
> Further I used Raptor (mini, Jan 7 2025) through GitHub Copilot in
> VSCode and Gemini Pro for ‘speeding up’ my writing and code. You can
> probably tell from my snarky language that I did not simply prompt AI
> to create a .qmd file for me, rather I use GitHub Copilot to avert
> writer’s block. There is some interesting research on `writing` and
> `editting` being cognitively distinct processes, with that in mind
> this is a human-and-AI-written and human-edited Tidy Tuesday post.

## Bonus

P.S. Bonus, below I have added additional translations of the map for
publishing in additional languages.

### English (Improved)

``` r
#LOCALIZED TEXT

LOCAL_LINKTREE <- 'Linktree'
LOCAL_SC <-'Source Code'
LOCAL_TITLE <- "The Greenlandic Diaspora"
LOCAL_SUB <- paste("Population Distribution of", scales::comma(global_pop_total), "Greenlanders (2025).")
LOCAL_CAP <-  "By Ahmet Akkoç | TidyTuesday 2026-01-06 \nData Sources: Statsbank Greenland (2023, 2025), Dataforsyningen (2024), The Humanitarian Data Exchange (2023), Wikipedia (2026)"
LOCAL_FILE <- "GL_DK_Pop_Map_Final_Refined_EN.png"
```

``` r
# ==============================================================================
# 1. SETUP INDIVIDUAL QR CODES
# ==============================================================================

create_qr_plot <- function(url, label) {
  qr_matrix <- qrcode::qr_code(url)
  qr_df <- expand.grid(x = 1:nrow(qr_matrix), y = ncol(qr_matrix):1)
  qr_df$val <- as.vector(qr_matrix)
  
  ggplot(qr_df, aes(x, y, fill = val)) +
    geom_tile() +
    scale_fill_manual(values = c("TRUE" = "black", "FALSE" = "white")) +
    coord_fixed() +
    theme_void() +
    labs(subtitle = label) +
    theme(
      legend.position = "none",
      plot.background = element_rect(fill = "transparent", color = NA),
      panel.background = element_rect(fill = "transparent", color = NA),
      plot.subtitle = element_text(family = FONT_FAMILY, size = 9, 
                                   hjust = 0.5, color = "black", 
                                   margin = margin(t = 2)),
      plot.margin = margin(0,0,0,0)
    )
}

qr_linktree <- create_qr_plot("https://linktr.ee/ahmet.akkoc", LOCAL_LINKTREE)
qr_source   <- create_qr_plot("https://github.com/madprogramer/tidytuesday/tree/main/2026/wk01", LOCAL_SC) 

# ==============================================================================
# 2. MAIN PLOT ASSEMBLY
# ==============================================================================


# --- GREENLAND (p1) ---
p1 <- ggplot() +
  geom_sf(data = gl_geo_pop, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 
  
  geom_label_repel(
    data = gl_labels,
    # trimws() removes any accidental spaces around the name
    aes(x = X, y = Y, label = paste0(
        trimws(name),
        "\n", 
        scales::comma(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25, 
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, 
    box.padding = 0.5,
    max.overlaps = Inf, 
    fill = scales::alpha("white", 0.85)
  ) +
  
  annotate("label", 
    x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), 
    y = bbox_gl["ymin"], 
    label = paste("Total:", scales::comma(gl_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines") 
  ) +
  annotation_scale(
    location = "br",         
    width_hint = 0.3,          
    style = "bar", 
    height = unit(0.2, "cm"), 
    bar_cols = c("black", "white"), 
    text_family = FONT_FAMILY,
    text_cex = 2.0,            
    pad_x = unit(0.5, "cm"),   
    pad_y = unit(0.5, "cm")    
  ) +
  ggtitle("Greenland")
```

    Warning in annotate("label", x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# --- DENMARK (p2) ---
p2 <- ggplot() +
  geom_sf(data = dk_geo_pop_filtered, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 

  geom_label_repel(
    data = dk_labels,
    aes(x = X, y = Y,
        label = paste0(gsub("København", "Copenhagen", trimws(name_gn_spell_spellofna_text)), 
                       '\n',
                        scales::comma(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25,
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, box.padding = 0.6,
    point.padding = 0.3, max.overlaps = Inf, fill = scales::alpha("white", 0.85)
  ) +

  annotate("label", 
    x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), 
    y = bbox_dk["ymin"], 
    label = paste("Total:", scales::comma(dk_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines")
  ) +
  annotation_scale(
    location = "br",         
    width_hint = 0.3,          
    style = "bar", 
    height = unit(0.2, "cm"), 
    bar_cols = c("black", "white"), 
    text_family = FONT_FAMILY,
    text_cex = 2.0,            
    pad_x = unit(0.5, "cm"),   
    pad_y = unit(0.5, "cm")    
  ) +
  ggtitle("Denmark")
```

    Warning in annotate("label", x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
p_rotw <- ggplot() +
  coord_fixed(xlim = c(-1, 1), ylim = c(-1, 1)) +
  geom_polygon(data = circle_coords, aes(x, y), fill = "white", color = "black") +
  geom_text(aes(x = 0, y = 0, 
                label = paste0("Rest of world:", "\n", scales::comma(rotw_pop_total)),"-t" ),
            fontface = "bold", 
            family = FONT_FAMILY,     # <--- Apply Font
            size = LABEL_SIZE_ROTW,   # <--- Apply Size
            lineheight = 0.25) +
  theme_void() + 
  base_theme_transparent
```

    Warning in geom_text(aes(x = 0, y = 0, label = paste0("Rest of world:", :
    Ignoring unknown aesthetics:

``` r
combined <- (p1 + p_rotw + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.35, 1), 
    guides = "collect"
  ) +
  plot_annotation(
    title = LOCAL_TITLE,
    subtitle = LOCAL_SUB,
    caption = LOCAL_CAP,
    theme = theme(
      plot.background = element_rect(fill = "#e0f3f8", colour = NA),
      plot.title = element_text(family = FONT_FAMILY, size = MAIN_TITLE_SIZE, face = "bold", hjust = 0.5, margin = margin(t=10, b=5)),
      plot.subtitle = element_text(family = FONT_FAMILY, size = SUBTITLE_SIZE, hjust = 0.5, margin = margin(b = 10)),
      plot.caption = element_text(family = FONT_FAMILY, size = 25, lineheight=0.35, color = "#000000", hjust = 0.5, margin = margin(t = 20)),
      legend.position = "bottom",
      legend.justification = "center",
      legend.direction = "horizontal",
      legend.text = element_text(family = FONT_FAMILY, size = 40),
      legend.title = element_text(family = FONT_FAMILY, size = 50, face = "bold"),
      legend.box.margin = margin(t = 20, b = 10),
      legend.background = element_rect(fill = NA, colour = NA)
    )
  )

# ==============================================================================
# 3. MANUAL STACKING (TIGHTER GAP)
# ==============================================================================

# THE FIX: 
# Reduced 'top' for the bottom QR from 0.20 to 0.17
# Reduced 'top' for the Linktree QR from 0.40 to 0.33
# This lowers the "ceiling" significantly.

final_with_qr <- combined + 
  
  # --- QR 1: Source Code (Bottom) ---
  inset_element(qr_source, 
                left = 0.88,   
                bottom = 0.01,  
                right = 0.99,  
                top = 0.17,     # Reduced height to close gap
                align_to = 'full') +
  
  # --- QR 2: Linktree (Stacked Tighter) ---
  inset_element(qr_linktree, 
                left = 0.88,   
                bottom = 0.17,  # Touching previous top
                right = 0.99,   
                top = 0.33,     # Much lower than before (was 0.40)
                align_to = 'full')

# --- SAVE ---
ggsave(LOCAL_FILE, final_with_qr, width = 8, height = 5.5, dpi = 300)
```

    Scale on map varies by more than 10%, scale bar may be inaccurate

### Türkçe

Switch to European format from here on out.

``` r
library(scales)
```


    Attaching package: 'scales'

    The following object is masked from 'package:purrr':

        discard

    The following object is masked from 'package:readr':

        col_factor

``` r
euro_style <- label_number(big.mark = ".", decimal.mark = ",")


scale_x_continuous <- function(...) ggplot2::scale_x_continuous(..., labels = euro_style)
scale_y_continuous <- function(...) ggplot2::scale_y_continuous(..., labels = euro_style)
euro_fmt <- scales::label_number(big.mark = ".", decimal.mark = ",", accuracy = 1)
```

``` r
LOCAL_LINKTREE <- 'Linktree'
LOCAL_SC <-'Kaynak Kodu'
LOCAL_TITLE <- "Grönlandlı Diyasporası"
LOCAL_SUB <- paste(euro_fmt(global_pop_total), "Grönlandlı'nın Nüfus Dağılımı (2025).")
LOCAL_CAP <-  "Hazırlayan: Ahmet Akkoç | TidyTuesday 2026-01-06 \nVeri Kaynakları: Statsbank Greenland (2023, 2025), Dataforsyningen (2024), The Humanitarian Data Exchange (2023), Vikipedi (2026)"
LOCAL_FILE <- "GL_DK_Pop_Map_Final_Refined_TR.png"
```

``` r
shared_fill_scale <- scale_fill_gradientn(
  colors = colorRampPalette(c(COLOR_gradient_low, COLOR_gradient_high))(200),
  trans = "sqrt",
  limits = c(0, 25000),
  breaks = c(0, 1000, 5000, 10000, 25000),
  labels = euro_fmt, 
  na.value = "#e0e0e0",
  name = "Grönlandlılar",
  
  guide = guide_colorbar(
    direction = "horizontal",
    title.position = "top",
    title.hjust = 0.5,
    barwidth = 15, 
    barheight = 1.0, 
    
    label.theme = element_text(size = 20, family = FONT_FAMILY), 
    title.theme = element_text(size = 30, family = FONT_FAMILY, face = "bold")
  )
)

# --- GREENLAND (p1) ---
p1 <- ggplot() +
  geom_sf(data = gl_geo_pop, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 
  
  geom_label_repel(
    data = gl_labels,
    # trimws() removes any accidental spaces around the name
    aes(x = X, y = Y, label = paste0(
        trimws(name),
        "\n", 
        euro_fmt(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25, 
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, 
    box.padding = 0.5,
    max.overlaps = Inf, 
    fill = scales::alpha("white", 0.85)
  ) +
  
  annotate("label", 
    x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), 
    y = bbox_gl["ymin"], 
    label = paste("Toplam:", euro_fmt(gl_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines") 
  ) +
  annotation_scale(
    location = "br",         
    width_hint = 0.3,          
    style = "bar", 
    height = unit(0.2, "cm"), 
    bar_cols = c("black", "white"), 
    text_family = FONT_FAMILY,
    text_cex = 2.0,            
    pad_x = unit(0.5, "cm"),   
    pad_y = unit(0.5, "cm")    
  ) +
  ggtitle("Grönland")
```

    Warning in annotate("label", x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# --- DENMARK (p2) ---
p2 <- ggplot() +
  geom_sf(data = dk_geo_pop_filtered, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 

  geom_label_repel(
    data = dk_labels,
    aes(x = X, y = Y,
        label = paste0(gsub("København", "Kopenhag", trimws(name_gn_spell_spellofna_text)), 
                       '\n',
                        euro_fmt(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25,
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, box.padding = 0.6,
    point.padding = 0.3, max.overlaps = Inf, fill = scales::alpha("white", 0.85)
  ) +

  annotate("label", 
    x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), 
    y = bbox_dk["ymin"], 
    label = paste("Toplam:", euro_fmt(dk_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines")
  ) +
  annotation_scale(
    location = "br",         
    width_hint = 0.3,          
    style = "bar", 
    height = unit(0.2, "cm"), 
    bar_cols = c("black", "white"), 
    text_family = FONT_FAMILY,
    text_cex = 2.0,            
    pad_x = unit(0.5, "cm"),   
    pad_y = unit(0.5, "cm")    
  ) +
  ggtitle("Danimarka")
```

    Warning in annotate("label", x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
p_rotw <- ggplot() +
  coord_fixed(xlim = c(-1, 1), ylim = c(-1, 1)) +
  geom_polygon(data = circle_coords, aes(x, y), fill = "white", color = "black") +
  geom_text(aes(x = 0, y = 0, 
                label = paste0("Dünya'nın Kalanı", "\n", euro_fmt(rotw_pop_total))),
            fontface = "bold", 
            family = FONT_FAMILY,     # <--- Apply Font
            size = LABEL_SIZE_ROTW,   # <--- Apply Size
            lineheight = 0.25) +
  theme_void() + 
  base_theme_transparent

qr_linktree <- create_qr_plot("https://linktr.ee/ahmet.akkoc", LOCAL_LINKTREE)
qr_source   <- create_qr_plot("https://github.com/madprogramer/tidytuesday/tree/main/2026/wk01", LOCAL_SC) 

# ==============================================================================
# 2. MAIN PLOT ASSEMBLY
# ==============================================================================

combined <- (p1 + p_rotw + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.35, 1), 
    guides = "collect"
  ) +
  plot_annotation(
    title = LOCAL_TITLE,
    subtitle = LOCAL_SUB,
    caption = LOCAL_CAP,
    theme = theme(
      plot.background = element_rect(fill = "#e0f3f8", colour = NA),
      plot.title = element_text(family = FONT_FAMILY, size = MAIN_TITLE_SIZE, face = "bold", hjust = 0.5, margin = margin(t=10, b=5)),
      plot.subtitle = element_text(family = FONT_FAMILY, size = SUBTITLE_SIZE, hjust = 0.5, margin = margin(b = 10)),
      plot.caption = element_text(family = FONT_FAMILY, size = 25, lineheight=0.35, color = "#000000", hjust = 0.5, margin = margin(t = 20)),
      legend.position = "bottom",
      legend.justification = "center",
      legend.direction = "horizontal",
      legend.text = element_text(family = FONT_FAMILY, size = 40),
      legend.title = element_text(family = FONT_FAMILY, size = 50, face = "bold"),
      legend.box.margin = margin(t = 20, b = 10),
      legend.background = element_rect(fill = NA, colour = NA)
    )
  )

# ==============================================================================
# 3. MANUAL STACKING (TIGHTER GAP)
# ==============================================================================

# THE FIX: 
# Reduced 'top' for the bottom QR from 0.20 to 0.17
# Reduced 'top' for the Linktree QR from 0.40 to 0.33
# This lowers the "ceiling" significantly.

final_with_qr <- combined + 
  
  # --- QR 1: Source Code (Bottom) ---
  inset_element(qr_source, 
                left = 0.88,   
                bottom = 0.01,  
                right = 0.99,  
                top = 0.17,     # Reduced height to close gap
                align_to = 'full') +
  
  # --- QR 2: Linktree (Stacked Tighter) ---
  inset_element(qr_linktree, 
                left = 0.88,   
                bottom = 0.17,  # Touching previous top
                right = 0.99,   
                top = 0.33,     # Much lower than before (was 0.40)
                align_to = 'full')

# --- SAVE ---
ggsave(LOCAL_FILE, final_with_qr, width = 8, height = 5.5, dpi = 300)
```

    Scale on map varies by more than 10%, scale bar may be inaccurate

### Dansk

``` r
LOCAL_LINKTREE <- 'Linktree'
LOCAL_SC <-'Kildekode'
LOCAL_TITLE <- "Den Grønlandske Diaspora"
LOCAL_SUB <- paste("Befolkningsfordeling af", euro_fmt(global_pop_total), "Grønlændere (2025).")
LOCAL_CAP <-  "Af Ahmet Akkoç | TidyTuesday 2026-01-06 \nDatakilder: Statsbank Greenland (2023, 2025), Dataforsyningen (2024), The Humanitarian Data Exchange (2023), Wikipedia (2026)"
LOCAL_FILE <- "GL_DK_Pop_Map_Final_Refined_DK.png"
```

``` r
shared_fill_scale <- scale_fill_gradientn(
  colors = colorRampPalette(c(COLOR_gradient_low, COLOR_gradient_high))(200),
  trans = "sqrt",
  limits = c(0, 25000),
  breaks = c(0, 1000, 5000, 10000, 25000),
  labels = euro_fmt, 
  na.value = "#e0e0e0",
  name = "Grønlændere",
  
  guide = guide_colorbar(
    direction = "horizontal",
    title.position = "top",
    title.hjust = 0.5,
    barwidth = 15, 
    barheight = 1.0, 
    
    label.theme = element_text(size = 20, family = FONT_FAMILY), 
    title.theme = element_text(size = 30, family = FONT_FAMILY, face = "bold")
  )
)

# --- GREENLAND (p1) ---
p1 <- ggplot() +
  geom_sf(data = gl_geo_pop, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 
  
  geom_label_repel(
    data = gl_labels,
    # trimws() removes any accidental spaces around the name
    aes(x = X, y = Y, label = paste0(
        trimws(name),
        "\n", 
        euro_fmt(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25, 
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, 
    box.padding = 0.5,
    max.overlaps = Inf, 
    fill = scales::alpha("white", 0.85)
  ) +
  
  annotate("label", 
    x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), 
    y = bbox_gl["ymin"], 
    label = paste("I alt:", euro_fmt(gl_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines") 
  ) +
  annotation_scale(
    location = "br",         
    width_hint = 0.3,          
    style = "bar", 
    height = unit(0.2, "cm"), 
    bar_cols = c("black", "white"), 
    text_family = FONT_FAMILY,
    text_cex = 2.0,            
    pad_x = unit(0.5, "cm"),   
    pad_y = unit(0.5, "cm")    
  ) +
  ggtitle("Grønland")
```

    Warning in annotate("label", x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# --- DENMARK (p2) ---
p2 <- ggplot() +
  geom_sf(data = dk_geo_pop_filtered, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 

  geom_label_repel(
    data = dk_labels,
    aes(x = X, y = Y,
        label = paste0(trimws(name_gn_spell_spellofna_text), 
                       '\n',
                        euro_fmt(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25,
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, box.padding = 0.6,
    point.padding = 0.3, max.overlaps = Inf, fill = scales::alpha("white", 0.85)
  ) +

  annotate("label", 
    x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), 
    y = bbox_dk["ymin"], 
    label = paste("I alt:", euro_fmt(dk_total_pop)),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines")
  ) +
  annotation_scale(
    location = "br",         
    width_hint = 0.3,          
    style = "bar", 
    height = unit(0.2, "cm"), 
    bar_cols = c("black", "white"), 
    text_family = FONT_FAMILY,
    text_cex = 2.0,            
    pad_x = unit(0.5, "cm"),   
    pad_y = unit(0.5, "cm")    
  ) +
  ggtitle("Danmark")
```

    Warning in annotate("label", x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
p_rotw <- ggplot() +
  coord_fixed(xlim = c(-1, 1), ylim = c(-1, 1)) +
  geom_polygon(data = circle_coords, aes(x, y), fill = "white", color = "black") +
  geom_text(aes(x = 0, y = 0, 
                label = paste0("Resten af verden", "\n", euro_fmt(rotw_pop_total))),
            fontface = "bold", 
            family = FONT_FAMILY,     # <--- Apply Font
            size = LABEL_SIZE_ROTW,   # <--- Apply Size
            lineheight = 0.25) +
  theme_void() + 
  base_theme_transparent

qr_linktree <- create_qr_plot("https://linktr.ee/ahmet.akkoc", LOCAL_LINKTREE)
qr_source   <- create_qr_plot("https://github.com/madprogramer/tidytuesday/tree/main/2026/wk01", LOCAL_SC) 

# ==============================================================================
# 2. MAIN PLOT ASSEMBLY
# ==============================================================================

combined <- (p1 + p_rotw + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.35, 1), 
    guides = "collect"
  ) +
  plot_annotation(
    title = LOCAL_TITLE,
    subtitle = LOCAL_SUB,
    caption = LOCAL_CAP,
    theme = theme(
      plot.background = element_rect(fill = "#e0f3f8", colour = NA),
      plot.title = element_text(family = FONT_FAMILY, size = MAIN_TITLE_SIZE, face = "bold", hjust = 0.5, margin = margin(t=10, b=5)),
      plot.subtitle = element_text(family = FONT_FAMILY, size = SUBTITLE_SIZE, hjust = 0.5, margin = margin(b = 10)),
      plot.caption = element_text(family = FONT_FAMILY, size = 25, lineheight=0.35, color = "#000000", hjust = 0.5, margin = margin(t = 20)),
      legend.position = "bottom",
      legend.justification = "center",
      legend.direction = "horizontal",
      legend.text = element_text(family = FONT_FAMILY, size = 40),
      legend.title = element_text(family = FONT_FAMILY, size = 50, face = "bold"),
      legend.box.margin = margin(t = 20, b = 10),
      legend.background = element_rect(fill = NA, colour = NA)
    )
  )

# ==============================================================================
# 3. MANUAL STACKING (TIGHTER GAP)
# ==============================================================================

# THE FIX: 
# Reduced 'top' for the bottom QR from 0.20 to 0.17
# Reduced 'top' for the Linktree QR from 0.40 to 0.33
# This lowers the "ceiling" significantly.

final_with_qr <- combined + 
  
  # --- QR 1: Source Code (Bottom) ---
  inset_element(qr_source, 
                left = 0.88,   
                bottom = 0.01,  
                right = 0.99,  
                top = 0.17,     # Reduced height to close gap
                align_to = 'full') +
  
  # --- QR 2: Linktree (Stacked Tighter) ---
  inset_element(qr_linktree, 
                left = 0.88,   
                bottom = 0.17,  # Touching previous top
                right = 0.99,   
                top = 0.33,     # Much lower than before (was 0.40)
                align_to = 'full')

# --- SAVE ---
ggsave(LOCAL_FILE, final_with_qr, width = 8, height = 5.5, dpi = 300)
```

    Scale on map varies by more than 10%, scale bar may be inaccurate

### Kalaallisut

``` r
LOCAL_LINKTREE <- 'Linktree'
LOCAL_SC <- 'Source Code'
LOCAL_TITLE <- "Kalaallit Siammarsimasut"
LOCAL_SUB <- paste0(
  "Kalaallit Nunaata inuisa ", 
  euro_fmt(global_pop_total), 
  "-it (2025) agguataarnerat."
)

LOCAL_CAP <- "Suliaqartoq: Ahmet Akkoç | TidyTuesday 2026-01-06 \nPaasissutissat: Kisitsisaataasivik (2023, 2025), Dataforsyningen (2024), The Humanitarian Data Exchange (2023), Wikipedia (2026)"

LOCAL_FILE <- "GL_DK_Pop_Map_Final_Refined_KAL.png"
```

``` r
shared_fill_scale <- scale_fill_gradientn(
  colors = colorRampPalette(c(COLOR_gradient_low, COLOR_gradient_high))(200),
  trans = "sqrt",
  limits = c(0, 25000),
  breaks = c(0, 1000, 5000, 10000, 25000),
  labels = euro_fmt, 
  na.value = "#e0e0e0",
  name = "Innuttaasut",
  
  guide = guide_colorbar(
    direction = "horizontal",
    title.position = "top",
    title.hjust = 0.5,
    barwidth = 15, 
    barheight = 1.0, 
    
    label.theme = element_text(size = 20, family = FONT_FAMILY), 
    title.theme = element_text(size = 30, family = FONT_FAMILY, face = "bold")
  )
)

# --- GREENLAND (p1) ---
p1 <- ggplot() +
  geom_sf(data = gl_geo_pop, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 
  
  geom_label_repel(
    data = gl_labels,
    # trimws() removes any accidental spaces around the name
    aes(x = X, y = Y, label = paste0(
        trimws(name),
        "\n", 
        euro_fmt(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25, 
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, 
    box.padding = 0.5,
    max.overlaps = Inf, 
    fill = scales::alpha("white", 0.85)
  ) +
  
  annotate("label", 
    x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), 
    y = bbox_gl["ymin"], 
    label = paste0("Katillugit: ", euro_fmt(gl_total_pop),'-t'),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines") 
  ) +
  annotation_scale(
    location = "br",         
    width_hint = 0.3,          
    style = "bar", 
    height = unit(0.2, "cm"), 
    bar_cols = c("black", "white"), 
    text_family = FONT_FAMILY,
    text_cex = 2.0,            
    pad_x = unit(0.5, "cm"),   
    pad_y = unit(0.5, "cm")    
  ) +
  ggtitle("Kalaallit Nunaat")
```

    Warning in annotate("label", x = mean(c(bbox_gl["xmin"], bbox_gl["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
# --- DENMARK (p2) ---
p2 <- ggplot() +
  geom_sf(data = dk_geo_pop_filtered, aes(fill = Greenlanders), color = "black") +
  shared_fill_scale +
  coord_sf(expand = FALSE, clip = "off") + 
  base_theme_transparent +
  
  theme(
    plot.margin = margin(0,0,0,0),
    plot.title = element_text(family = FONT_FAMILY, size = COUNTRY_TITLE_SIZE, 
                              hjust = 0.5, face = "bold", vjust = -1)
  ) + 

  geom_label_repel(
    data = dk_labels,
    aes(x = X, y = Y,
        label = paste0( trimws(name_gn_spell_spellofna_text), 
                       '\n',
                        euro_fmt(Greenlanders))),
    size = LABEL_SIZE_CITY, 
    family = FONT_FAMILY,
    lineheight = 0.25,
    label.padding = unit(0.15, "lines"),
    
    min.segment.length = 0, box.padding = 0.6,
    point.padding = 0.3, max.overlaps = Inf, fill = scales::alpha("white", 0.85)
  ) +

  annotate("label", 
    x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), 
    y = bbox_dk["ymin"], 
    label = paste0("Katillugit: ", euro_fmt(gl_total_pop),'-t'),
    vjust = 1, nudge_y = -30000, 
    size = LABEL_SIZE_TOTAL, 
    family = FONT_FAMILY, 
    fontface = "bold", 
    fill = scales::alpha("white", 0.9),
    label.padding = unit(0.2, "lines")
  ) +
  annotation_scale(
    location = "br",         
    width_hint = 0.3,          
    style = "bar", 
    height = unit(0.2, "cm"), 
    bar_cols = c("black", "white"), 
    text_family = FONT_FAMILY,
    text_cex = 2.0,            
    pad_x = unit(0.5, "cm"),   
    pad_y = unit(0.5, "cm")    
  ) +
  ggtitle("Danmarki")
```

    Warning in annotate("label", x = mean(c(bbox_dk["xmin"], bbox_dk["xmax"])), :
    Ignoring unknown parameters: `nudge_y`

``` r
p_rotw <- ggplot() +
  coord_fixed(xlim = c(-1, 1), ylim = c(-1, 1)) +
  geom_polygon(data = circle_coords, aes(x* 1.1, y* 1.1), fill = "white", color = "black") +
  geom_text(aes(x = 0, y = 0, 
                label = paste0("Nunarsuup\nsinnera:", "\n", euro_fmt(rotw_pop_total)),"-t" ),
            fontface = "bold", 
            family = FONT_FAMILY,     # <--- Apply Font
            size = LABEL_SIZE_ROTW,   # <--- Apply Size
            lineheight = 0.25) +
  theme_void() + 
  base_theme_transparent
```

    Warning in geom_text(aes(x = 0, y = 0, label = paste0("Nunarsuup\nsinnera:", :
    Ignoring unknown aesthetics:

``` r
qr_linktree <- create_qr_plot("https://linktr.ee/ahmet.akkoc", LOCAL_LINKTREE)
qr_source   <- create_qr_plot("https://github.com/madprogramer/tidytuesday/tree/main/2026/wk01", LOCAL_SC) 

# ==============================================================================
# 2. MAIN PLOT ASSEMBLY
# ==============================================================================

combined <- (p1 + p_rotw + p2) + 
  plot_layout(
    ncol = 3, 
    widths = c(1, 0.35, 1), 
    guides = "collect"
  ) +
  plot_annotation(
    title = LOCAL_TITLE,
    subtitle = LOCAL_SUB,
    caption = LOCAL_CAP,
    theme = theme(
      plot.background = element_rect(fill = "#e0f3f8", colour = NA),
      plot.title = element_text(family = FONT_FAMILY, size = MAIN_TITLE_SIZE, face = "bold", hjust = 0.5, margin = margin(t=10, b=5)),
      plot.subtitle = element_text(family = FONT_FAMILY, size = SUBTITLE_SIZE, hjust = 0.5, margin = margin(b = 10)),
      plot.caption = element_text(family = FONT_FAMILY, size = 25, lineheight=0.35, color = "#000000", hjust = 0.5, margin = margin(t = 20)),
      legend.position = "bottom",
      legend.justification = "center",
      legend.direction = "horizontal",
      legend.text = element_text(family = FONT_FAMILY, size = 40),
      legend.title = element_text(family = FONT_FAMILY, size = 50, face = "bold"),
      legend.box.margin = margin(t = 20, b = 10),
      legend.background = element_rect(fill = NA, colour = NA)
    )
  )

# ==============================================================================
# 3. MANUAL STACKING (TIGHTER GAP)
# ==============================================================================

# THE FIX: 
# Reduced 'top' for the bottom QR from 0.20 to 0.17
# Reduced 'top' for the Linktree QR from 0.40 to 0.33
# This lowers the "ceiling" significantly.

final_with_qr <- combined + 
  
  # --- QR 1: Source Code (Bottom) ---
  inset_element(qr_source, 
                left = 0.88,   
                bottom = 0.01,  
                right = 0.99,  
                top = 0.17,     # Reduced height to close gap
                align_to = 'full') +
  
  # --- QR 2: Linktree (Stacked Tighter) ---
  inset_element(qr_linktree, 
                left = 0.88,   
                bottom = 0.17,  # Touching previous top
                right = 0.99,   
                top = 0.33,     # Much lower than before (was 0.40)
                align_to = 'full')

# --- SAVE ---
ggsave(LOCAL_FILE, final_with_qr, width = 8, height = 5.5, dpi = 300)
```

    Scale on map varies by more than 10%, scale bar may be inaccurate
