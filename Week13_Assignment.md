# Week 13 Assignment

2026-12-10

# Assignment

### Purpose

The goal of this assignment is to practice writing and using for loops
for iteration.

### Task

Write R code to successfully answer each question below.

### Criteria for Success

- Code is within the provided code chunks or new code chunks are created
  where necessary
- Code chunks run without errors
- Code chunks have brief comments indicating which code is answering
  which part of the question
- Code will be assessed as follows:
  - Produces the correct answer using the requested approach: 100%
  - Generally uses the right approach, but a minor mistake results in an
    incorrect answer: 90%
  - Attempts to solve the problem and makes some progress using the core
    concept, but returns the wrong answer and does not demonstrate
    comfort with the core concept: 50%
  - Answer demonstrates a lack of understanding of the core concept: 0%
- Any questions requiring written answers are answered with sufficient
  detail

### Due Date

Nov 24 before class

# Assignment Exercises

### Set Up

Be sure to load the `tidyverse` to use later in the assignment.

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.2.2     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

### 1. For Loop Basics (30 pts)

Complete the following tasks.

**HINT!** I recommend copying the commented code and making changes to
the copy. That way, if you have made edits that you haven’t kept track
of, you have the original code to start over as needed.

1.  The code below prints the numbers 1 through 5 one line at a time.
    Modify it to print each of these numbers multiplied by 3.

``` r
numbers <- c(1, 2, 3, 4, 5)
for (number in numbers){
  numbers <- 3 * number
  print(numbers)
  }
```

    [1] 3
    [1] 6
    [1] 9
    [1] 12
    [1] 15

2.  Write a for loop that loops over the following vector and prints out
    the mass in kilograms (`mass_kg = mass_lb / 2.2`)

``` r
mass_lbs <- c(2.2, 3.5, 9.6, 1.2)
for (mass_lb in mass_lbs){
  mass_kg <- mass_lb / 2.2
  print(mass_kg)
}
```

    [1] 1
    [1] 1.590909
    [1] 4.363636
    [1] 0.5454545

3.  Complete the code below so that it prints out the name of each bird
    one line at a time.

``` r
birds <- c("robin", "woodpecker", "blue jay", "sparrow")
for (i in 1:length(birds)){
  print(birds[i])
  }
```

    [1] "robin"
    [1] "woodpecker"
    [1] "blue jay"
    [1] "sparrow"

4.  Complete the code below so that it stores one area for each radius.

``` r
radius <- c(1.3, 2.1, 3.5)
areas <- vector(mode = "numeric", length = length(radius))
for (i in 1:length(areas)){
areas[i] <- pi * radius[i] ^ 2
}
areas
```

    [1]  5.309292 13.854424 38.484510

5.  Complete the code below to calculate an area for each pair of
    `lengths` and `widths`, store the areas in a vector, and after they
    are all calculated print them out:

``` r
lengths <- c(1.1, 2.2, 1.6)
widths <- c(3.5, 2.4, 2.8)
areas <- vector(mode = "numeric",
                length = length(lengths * widths))
for (i in 1:length(lengths * widths)) {
  areas[i] <- lengths[i] * widths[i]
  }
areas
```

    [1] 3.85 5.28 4.48

### 2. Size Estimates by Name (30 pts)

This is a followup to “Size Estimates by Name” from last week.

Download the `dinosaur_lengths.csv` file from D2L and place it in the
correct directory. Read the file into R.

Write a function `mass_from_length()` that uses the equation
`mass <- a * length^b` to estimate the size of a dinosaur from its
length. This function should take two arguments, `length` and `species`.
For each of the following inputs for `species`, so use the associated
`a` and `b` values to estimate the species mass using these equations:

- *Stegosauria*: `mass = 10.95 * length ^ 2.64` ([Seebacher
  2001](http://www.jstor.org/stable/4524171)).
- *Theropoda*: `mass = 0.73 * length ^ 3.63` ([Seebacher
  2001](http://www.jstor.org/stable/4524171)).
- *Sauropoda*: `mass = 214.44 * length ^ 1.46` ([Seebacher
  2001](http://www.jstor.org/stable/4524171)).
- For any other value of `species`: `mass = 25.37 * length ^ 2.49`

1.  Use this function and a `for` loop to calculate the estimated mass
    for each dinosaur, store the masses in a vector, and after all of
    the calculations are complete show the first few items in the vector
    using `head()`.
2.  Add the results in the vector back to the original data frame. Show
    the first few rows of the data frame using `head()`.
3.  Calculate the mean mass for each `species` using `dplyr` (no `for`
    loops).

``` r
library(dplyr)
Dinosaur<-read_csv("dinosaur_lengths.csv")
```

    Rows: 500 Columns: 2
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): species
    dbl (1): lengths

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
Dinosaur
```

    # A tibble: 500 × 2
       species      lengths
       <chr>          <dbl>
     1 Stegosauria     18.5
     2 Ankylosauria    16.4
     3 Ankylosauria    23.7
     4 Sauropoda       23.9
     5 Ankylosauria    21.7
     6 Ankylosauria    21.4
     7 Theropoda       22.3
     8 Theropoda       15.2
     9 Theropoda       21.4
    10 Stegosauria     22.8
    # ℹ 490 more rows

``` r
get_mass_from_length_by_name <- function(name,length) {
  if(name == "Stegosauria") {
    mass <- 10.95 * length ^ 2.64
  } else if(name == "Theropoda") {
    mass <- 0.73 * length ^ 3.63 
  } else if(name == "Sauropoda") {
    mass <- 214.44 * length ^ 1.46
  } else {
    mass <- 25.37 * length ^ 2.49
  }
  return(mass)
}

#a
masses <- vector(mode= "numeric", length = nrow(Dinosaur))
for( i in 1:nrow(Dinosaur)){
  masses[i]<-get_mass_from_length_by_name(Dinosaur$species[i],Dinosaur$lengths[i])
}
head(masses)
```

    [1] 24341.68 27017.90 67453.38 22114.19 53884.76 52026.34

``` r
masses
```

      [1]  24341.681  27017.903  67453.385  22114.190  53884.759  52026.344
      [7]  57349.470  14160.494  49677.749  42105.917  10221.747  15339.988
     [13]  70624.102  23883.825  28552.864  18801.370  19438.673  49355.616
     [19]  19607.970  16032.845  49000.667  50350.112  15969.078  29582.848
     [25]  15201.456  12980.541   9937.867   9599.415  49245.963  23846.751
     [31]  53805.661  53326.467  44468.206  15554.977  18544.119  53797.122
     [37]  24006.414  82492.318  17909.041  38694.503  80303.181  19592.802
     [43]  10614.785  29560.809  71658.477  67080.579  83961.661  48056.243
     [49]  26284.040  21766.002  63571.873   5480.255  33917.314  22778.032
     [55]  13819.165  21154.149  17635.099  14577.594  24547.408  14032.340
     [61]  30231.694  39387.229  11293.886  72743.800  23679.901  64258.574
     [67]  14931.085  16323.818   9763.574  49650.743  51311.261   7599.703
     [73]  42515.789  34097.022  23645.771  29052.218  46920.035  70529.031
     [79]   9484.528  44918.762  68340.494  44959.626  66211.479  48249.486
     [85]  11730.174  53383.309  52295.177  30410.778  32692.589  35709.058
     [91]  40358.292  38891.137  30878.439  19125.425  41568.769  45255.186
     [97]   8697.216  19627.357  40089.476  73091.694  13411.390  33157.499
    [103]  10874.733  24554.930  16819.494  18421.449  47331.734  19645.723
    [109]  38206.241  53196.019  22346.109  63627.457  22685.103  33116.123
    [115]  13613.983  34685.790  41788.932  18654.525  43941.397 101482.428
    [121]  89149.257  36031.232  20820.837  48261.689  22232.852  59702.598
    [127]  88372.183  16321.774  22748.880  88206.724  22037.148  11308.082
    [133]  57205.917  25987.768  49818.253  13106.766  53208.680  32112.443
    [139]  55193.143  16984.463  10859.926  93973.020  52342.265  19151.788
    [145]  93683.154  13954.186  45383.035  15021.820  35933.327 140435.607
    [151]  20467.332  23869.639  29763.860  49939.780  15211.979  57098.945
    [157]  23588.700  27381.008  85932.513  71891.314   9331.295  14232.179
    [163]  32154.790  32005.502  16613.444   7904.857  56630.975  26352.263
    [169]  19880.480  15543.679  15493.654  13546.034  44830.073  36095.081
    [175]  42437.608  48670.468  19236.798  51637.913  59681.734  44120.181
    [181]   9535.583  59840.348  47309.303  36074.016  54121.896  44822.176
    [187]  14232.684  34751.496  11292.437  57791.773  49994.243  43597.716
    [193]  22002.082  19554.166  13223.770  15403.296  49751.285  68935.505
    [199]   9172.206  90096.476  25796.762  50594.426  61952.966  20132.528
    [205]  34580.529  13979.439  15481.074  12104.000  21789.436  54009.090
    [211]  13812.364   8071.939  21144.506  44097.848  16250.303  70065.996
    [217]  11170.349  22826.560  40885.088  17292.043  18394.391  50267.629
    [223]  70791.032  28464.276  41431.346  38283.875  14242.918  36183.349
    [229]  97264.774  52014.366  32865.058  21084.066  11906.150  17964.362
    [235]  14844.497  13079.836  76048.107  18843.875  64162.537  30737.511
    [241]  37983.026  18711.957  22636.970  29868.755  42799.606  41040.814
    [247]  43632.463 103600.943  31137.202  40914.372  10330.761  23659.805
    [253]  19126.024  17175.845  28017.230  54437.041  44031.570  20657.057
    [259]  13275.051  98755.593   8222.362  45088.778 108964.075  56081.862
    [265]   5845.741  26356.588  72062.043  59636.239  14857.582  45043.701
    [271]  47427.024  34572.838  68032.864  11807.182  27575.709  18177.367
    [277]  60256.855  22108.648  33908.940  37164.558  26198.900  39573.238
    [283]  21150.927  45862.941  23366.240  16165.694  10263.470  17895.161
    [289]  24026.928  33497.651  35268.938  15770.110  48190.121  33107.401
    [295]  20523.437  21387.730  15771.706  12632.938  28352.199  10401.651
    [301]  41162.369  16740.472  29576.590  28831.907  21622.906  50282.116
    [307]  26736.709  18663.882  10872.689  13072.222  35308.681  17145.703
    [313]  19620.530   1550.370  74993.797  11509.202  16574.358  94984.150
    [319]   9448.048  56370.430  32075.712  47899.078  27521.456  24907.229
    [325]  12800.024  34456.895  39803.110  19137.794   9084.302  61601.958
    [331]  20396.019   7636.822  15452.482  53609.164  11482.576  75963.091
    [337]  21323.042  17062.973  24482.018  19394.529  61929.256  54626.894
    [343]  29113.203  53044.431  17891.216  21665.733  21611.857  13917.623
    [349]  21715.000  44285.004  10525.601  31777.548  45932.499  16396.801
    [355]  78952.154  21020.829   9499.589  39867.938  11886.269  13597.168
    [361] 110345.215  32610.060  50496.496  23180.857  20838.975  27426.143
    [367]  51655.501  52241.022  27527.983  40947.425  26691.614  23152.573
    [373]  43419.737  44236.593  60396.602  15878.961  70561.697  17374.235
    [379]  10332.362  34844.884  59170.501  43839.492  28327.574  10259.928
    [385]  24344.124  80738.440  23490.643  15151.289  40052.674  31011.453
    [391]  22601.611  36300.595  28716.671  21434.730  35806.670  27977.292
    [397]  13912.492  50491.722  69180.551  45387.391  21638.866  12782.316
    [403]  52271.287  41075.968  19955.436  74279.377  19250.194  19647.872
    [409]  39022.265  53729.749  35271.738   9446.876  33097.292  70044.174
    [415]  23694.389  15501.027  13490.363   7311.070  63156.403  40543.550
    [421]  19942.976  30055.308  26008.034  26888.995  62185.578  18102.809
    [427] 125939.133  17460.225  31886.388  14393.863  83699.895  62045.506
    [433]  60194.052  36753.957  80988.924  39064.253  32061.537  51247.465
    [439]  67466.670  17627.746  24171.682  25917.752  67098.902  57633.184
    [445]  17699.295  18903.752  13127.745  17295.450  42209.926  23426.667
    [451] 118937.988  50685.788  18165.832  41005.544  46816.660  31808.088
    [457]  53237.908  23121.375  25937.746  37975.734  47637.068  42096.208
    [463] 127540.554  94693.878  12313.099  24276.516  15500.675  16109.794
    [469]  15965.471  54296.492  44227.748  47230.765  14365.977 153749.934
    [475]  59143.016  18524.301   6227.675  13606.978  47194.014  19408.712
    [481]  49146.996 103896.484  38059.728  41076.716  46707.004  30013.153
    [487]  41805.513  20113.277  24071.440  34038.279  39871.049   8489.727
    [493]  24349.181  47621.347  33751.531  44921.367  26262.993  16883.382
    [499]  14444.693  13358.074

``` r
#b
for (i in 1:nrow(Dinosaur)){
  Dinosaur$masses[i] <-
    get_mass_from_length_by_name(Dinosaur$species[i], Dinosaur$lengths[i])
}
```

    Warning: Unknown or uninitialised column: `masses`.

``` r
Dinosaur
```

    # A tibble: 500 × 3
       species      lengths masses
       <chr>          <dbl>  <dbl>
     1 Stegosauria     18.5 24342.
     2 Ankylosauria    16.4 27018.
     3 Ankylosauria    23.7 67453.
     4 Sauropoda       23.9 22114.
     5 Ankylosauria    21.7 53885.
     6 Ankylosauria    21.4 52026.
     7 Theropoda       22.3 57349.
     8 Theropoda       15.2 14160.
     9 Theropoda       21.4 49678.
    10 Stegosauria     22.8 42106.
    # ℹ 490 more rows

``` r
#c summarise(namecolumn=mean(column))
Dinosaur_Average<-Dinosaur|>
group_by(species) |>
summarise(average =mean(masses))
Dinosaur_Average
```

    # A tibble: 4 × 2
      species      average
      <chr>          <dbl>
    1 Ankylosauria  46819.
    2 Sauropoda     16104.
    3 Stegosauria   31924.
    4 Theropoda     45572.

### 3. Multi-file Analysis (20 pts)

You have satellite collars on a number of different individuals and want
to be able to quickly look at all of their recent movements at once. The
data is posted daily to a URL that contains one csv file for each
individual: [zip
file](http://www.datacarpentry.org/semester-biology/data/individual_collar_data.zip)

Start your solution by:

- Download the zip file from the link above. Place the zip file in the
  appropriate sub-directory, if you have them.
- Unzip it using the `unzip()` function
- Obtain a list of all of the files with file names matching the pattern
  `"collar-data-.*.txt"` (using `list.files()`)

1.  Use a loop to load each of these files into R and make a line plot
    (using `geom_path()`) for each file with `long` on the `x` axis and
    `lat` on the `y` axis.

    Graphs, like other types of output, won’t display inside a loop
    unless you explicitly display them, so you need put your `ggplot()`
    command inside a `print()` statement. Do this by saving the output
    of the ggplot function as an object and then printing that object.

    Include the name of the file in the graph as the graph title using
    the `labs` function (`labs(title = ...)`).

2.  Add code to the loop to calculate the minimum and maximum latitude
    in the file, and store these values, along with the name of the
    file, in a data frame.

    Show the data frame as output.

``` r
unzip(zipfile = "Data/locations.zip", exdir = "Data/")
unzip(zipfile = "Data/individual_collar_data.zip", exdir = "Data/")
Individual_Collar_Data<- list.files(path = "Data/",
                                     pattern = "collar-data.*.txt")
Individual_Collar_Data
```

     [1] "collar-data-A1-2016-02-26.txt"  "collar-data-B2-2016-02-26.txt" 
     [3] "collar-data-C3-2016-02-26.txt"  "collar-data-D4-2016-02-26.txt" 
     [5] "collar-data-E5-2016-02-26.txt"  "collar-data-F6-2016-02-26.txt" 
     [7] "collar-data-G7-2016-02-26.txt"  "collar-data-H8-2016-02-26.txt" 
     [9] "collar-data-I9-2016-02-26.txt"  "collar-data-J10-2016-02-26.txt"

``` r
#a
for (i in 1:length(Individual_Collar_Data)){
  Collars <- Individual_Collar_Data[i]
Collar_Data <- read.csv(paste0("Data/", Collars))
Collar_Plot<-ggplot(Collar_Data,aes(x=long, y=lat))+
  geom_path()+
  labs(title = Collars)
print(Collar_Plot)
}
```

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-1.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-2.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-3.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-4.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-5.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-6.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-7.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-8.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-9.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-10.png)

``` r
#b
Output_Collar <- data.frame(file_name=vector("character", length(Individual_Collar_Data)),
                            max_lat=vector("numeric",length(Individual_Collar_Data)),
                            min_lat=vector("numeric",length(Individual_Collar_Data)))
Output_Collar
```

       file_name max_lat min_lat
    1                  0       0
    2                  0       0
    3                  0       0
    4                  0       0
    5                  0       0
    6                  0       0
    7                  0       0
    8                  0       0
    9                  0       0
    10                 0       0

``` r
for (i in 1:length(Individual_Collar_Data)){
  Collars <- Individual_Collar_Data[i]
  Collar_Data <- read.csv(paste0("Data/", Collars))
  Output_Collar$file_name[i] <- Collars
  Output_Collar$min_lat[i] <-
    min(Collar_Data$lat)
  Output_Collar$max_lat[i] <-
    max(Collar_Data$lat)
  
  Collar_Plot<-ggplot(Collar_Data,aes(x=long, y=lat))+
    geom_path()+
    labs(title = Collars)
  print(Collar_Plot)
}
```

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-11.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-12.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-13.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-14.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-15.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-16.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-17.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-18.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-19.png)

![](Week13_Assignment_files/figure-commonmark/unnamed-chunk-8-20.png)

### 4. DNA or RNA (20 points)

This question has you write a function and then use the function in
several different forms of iteration.

1.  Write a function that determines if a sequence of base pairs is DNA,
    RNA, or if it is not possible to tell given the sequence provided.
    RNA has the base Uracil (“u”) instead of the base Thymine (“t”), so
    sequences that contain a “u” are RNA, sequences with a “t” are DNA,
    and sequences with neither are unknown.

    Name the function `dna_or_rna()` and have it take `sequence` as an
    argument. Have the function return one of three outputs: “DNA”,
    “RNA”, or “UNKNOWN”.

    *HINT: Remember our work with character strings and the `stringr`
    package from the `tidyverse` (Week 7)?*

``` r
dna_or_rna<-function(sequence){
  if (str_detect(sequence,"t")){
    output<-"DNA"
  }
  else if (str_detect(sequence,"u")){
    output<-"RNA"
  }
  else {output<-"unknown"
  }
  return(output)
}
```

2.  Use the function to determine the sequence type for the following
    sequences.

``` r
seq1 <- "ttgaatgccttacaactgatcattacacaggcggcatgaagcaaaaatatactgtgaaccaatgcaggcg"
seq2 <- "gauuauuccccacaaagggagugggauuaggagcugcaucauuuacaagagcagaauguuucaaaugcau"
seq3 <- "gaaagcaagaaaaggcaggcgaggaagggaagaagggggggaaacc"

dna_or_rna(seq1)
```

    [1] "DNA"

``` r
dna_or_rna(seq2)
```

    [1] "RNA"

``` r
dna_or_rna(seq3)
```

    [1] "unknown"

Before tackling the next questions (c-g), run the following code chunk
to create a vector called sequences.

``` r
sequences <- c("ttgaatgccttacaactgatcattacacaggcggcatgaagcaaaaatatactgtgaaccaatgcaggcg",
              "gauuauuccccacaaagggagugggauuaggagcugcaucauuuacaagagcagaauguuucaaaugcau",
              "gaaagcaagaaaaggcaggcgaggaagggaagaagggggggaaacc",
              "guuuccuacaguauuugaugagaaugagagcaccugaucagguggauaaggaagaugaagacu",
              "gauaaggaagaugaagacuuucaggaaucuaauaaaaugcacuccaugaauggauucauguaugggaaucagccggguc")
```

3.  Use the function you wrote and a `for` loop to create a vector of
    sequence types for the values in sequences

    ``` r
    DNARNADETECT<- vector(mode="character",length=length(sequences))
    for (i in 1:length(sequences)) {
      DNARNADETECT[i]<-dna_or_rna(sequences[i])
    }
    head(DNARNADETECT)
    ```

        [1] "DNA"     "RNA"     "unknown" "RNA"     "RNA"    

4.  Use the function and a `for` loop to create a data frame that
    includes a column of sequences and a column of their types.

    ``` r
    DNARNADETECT2<- data.frame(type=vector("character",length=length(sequences)),
                              sequences=vector("character",length=length(sequences)))
    for (i in 1:length(sequences)) {
      DNARNADETECT2$type[i]<-dna_or_rna(sequences[i])
      DNARNADETECT2$sequences[i]<-sequences[i]
    }
    head(DNARNADETECT2)
    ```

             type
        1     DNA
        2     RNA
        3 unknown
        4     RNA
        5     RNA
                                                                                sequences
        1          ttgaatgccttacaactgatcattacacaggcggcatgaagcaaaaatatactgtgaaccaatgcaggcg
        2          gauuauuccccacaaagggagugggauuaggagcugcaucauuuacaagagcagaauguuucaaaugcau
        3                                  gaaagcaagaaaaggcaggcgaggaagggaagaagggggggaaacc
        4                 guuuccuacaguauuugaugagaaugagagcaccugaucagguggauaaggaagaugaagacu
        5 gauaaggaagaugaagacuuucaggaaucuaauaaaaugcacuccaugaauggauucauguaugggaaucagccggguc

5.  This time, instead of using the function, place the `if`-`else`
    portion of your function directly into the `for` loop. Modify the
    code so that it successfully creates the same output as (d) above.
    Remember to “reset” the data frame that will hold the output so it
    is empty before you start your loop.

    ``` r
    DNARNADETECT2<- data.frame(type=vector("character",length=length(sequences)),
                               sequences=vector("character",length=length(sequences)))
    for (i in 1:length(sequences)) {
      if (str_detect(sequences[i],"t")){
        output<-"DNA"
      }
      else if (str_detect(sequences[i],"u")){
        output<-"RNA"
      }
      else {output<-"unknown"
      }
      DNARNADETECT2$type[i]<-output
      DNARNADETECT2$sequences[i]<-sequences[i]
    }
    head(DNARNADETECT2)
    ```

             type
        1     DNA
        2     RNA
        3 unknown
        4     RNA
        5     RNA
                                                                                sequences
        1          ttgaatgccttacaactgatcattacacaggcggcatgaagcaaaaatatactgtgaaccaatgcaggcg
        2          gauuauuccccacaaagggagugggauuaggagcugcaucauuuacaagagcagaauguuucaaaugcau
        3                                  gaaagcaagaaaaggcaggcgaggaagggaagaagggggggaaacc
        4                 guuuccuacaguauuugaugagaaugagagcaccugaucagguggauaaggaagaugaagacu
        5 gauaaggaagaugaagacuuucaggaaucuaauaaaaugcacuccaugaauggauucauguaugggaaucagccggguc

6.  OPTIONAL: Use the function and `sapply` to create a vector of
    sequence types for the values in sequences

7.  OPTIONAL: Use the function, and `mutate()` to create a data frame
    that includes a column of sequences and a column of their types.
    First, run the following line of code to turn the sequence vector
    into a dataframe.

``` r
seq_df <- as.data.frame(sequences)
```

## Turning in Your Assignment

As with the last few weeks, you will be submitting your assignment by
submitting the link to your GitHub repository.

**Remember!** You should “Render” your assignments to markdown (.md)
files and push all files, including the `.md` file, to GitHub.
