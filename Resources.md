Git
* git branch -D branchName
* git branch -d branchName
* git merge branchName


***
R

* tmap
  *  https://channel9.msdn.com/Events/useR-international-R-User-conferences/useR-International-R-User-2017-Conference/Exploring-and-presenting-maps-with-tmap
  *  color/palette issues: https://github.com/mtennekes/tmap/issues/181
* start of tidyverse notes
  * dplyr
    * filter					
    * select (columns/variables, can be used to order columns)					
    * mutate (add or alter columns/variable)			
    * arrange (rows)					
    * group_by					
      * summarize
        * n (count)
        * sum
        * mean	
        * row_number (to get ranks within each group?)
    * ungroup
    * pull					
      * e.g: dataFrame %>% filter(variable1 == myValue) %>% pull(variable2)
* headtail(df)
* glimpse(df)
      * like a transposed version of print: columns run down the page, and data runs across. This makes it possible to see every column in a data frame.

* path

* styple example:

`tags$head(tags$style(HTML('`
                                `.skin-blue .main-header .logo {`
                                `background-color: #3c8dbc;`
                                `}`
                                `.skin-blue .main-header .logo:hover {`
                                `background-color: #3c8dbc;`
                                `}`
                                `.main-header .logo {`
                                `font-family: Tahoma, Geneva, sans-serif;`
                                `font-weight: bold;`
                                `font-size: 20px;`
                                `}`
                                `')),`


