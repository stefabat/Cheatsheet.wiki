### In the console

To plot data points store in "file.dat", the data should be organized in columns. The first row can include words labeling the content of the columns, and these can be automatically set to be in the legend

Simple plot of data points, first column contains the x values, and the other columns contain different data

    plot 'file.dat' using 1:2
Double quotes can also be used for everything which is expected to be a STRING

    plot "file.dat" using 1:2
However, it is advised to use single quotes because they are compatible with LaTex (see later).

The keyword `using` can be abbreviated by simply `u`

    plot 'file.dat' u 1:2
If the first line of the columns is a STRING, this can be automatically read in and used in the legend

    plot 'file.dat' u 1:2 title columnhead
If we want to keep the first plot and superimpose a second set of data points

    replot 'file.dat' u 1:3 title columnhead
Alternatively, we can plot everything at once

    plot 'file.dat' u 1:2 title columnhead, '' u 1:3 title columnhead
If we want to fit the data points, we can use the `fit` command

####General commands

    set term    

####Axes and grids

    set grid
    unset grid
    set xzeroaxis lt -1    # lt -1 makes it the same as the border lines
    set yzeroaxis lt -1

####Ranges and labels

    xrange [xmin:xmax]
    yrange [ymin:ymax]
    xlabel 'Whatever it is, like a simple $x$'
    ylabel 'Whatever it is, even Latex formulas $y=\sin{x}$'

