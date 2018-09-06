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