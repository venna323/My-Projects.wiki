### Resurrected users
<details>
<summary>
Month
</summary>
<i>Measuring resurrected users:
Outputs User pseudo ID's for users in a month</i>


Code:
<pre>

SELECT distinct user_pseudo_id
                              FROM 
                                  `map-project-refactor.analytics_174510887.events_*` 
                              where event_name ='user_engagement' and event_date between '20200801' and '20200831' and  user_pseudo_id in(SELECT distinct user_pseudo_id
                              FROM 
                                  `map-project-refactor.analytics_174510887.events_*` 
                              where event_name ='first_open' and event_date between '20200801' and '20200831') 
                                
                              
and user_pseudo_id in( SELECT 
 user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` temp1
WHERE  event_name<>'user_engagement'
        and event_date between '20200901' and '20200930' and not exists( SELECT 
 user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` temp2
WHERE  temp1.user_pseudo_id=temp2.user_pseudo_id and  event_name='user_engagement'
        and event_date between '20200901' and '20200930')     
 
and user_pseudo_id in(SELECT 
user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` 
WHERE  event_name='user_engagement'
        and event_date between '20201001' and '20201031' )    )   
 
</pre>

</details>  

<details>
<summary>
Rolling days
</summary>
<i>Measuring resurrected users:
Outputs User pseudo ID's for users in a rolling days</i>

Code:
<pre>
SELECT distinct user_pseudo_id
                              FROM 
                                  `map-project-refactor.analytics_174510887.events_*` 
                              where event_name ='user_engagement' and PARSE_DATE("%Y%m%d",event_date) between  DATE_ADD(CURRENT_DATE(), INTERVAL -90 DAY)  and DATE_ADD(CURRENT_DATE(), INTERVAL -61 DAY) and  user_pseudo_id in(SELECT distinct user_pseudo_id
                              FROM 
                                  `map-project-refactor.analytics_174510887.events_*` 
                              where event_name ='first_open' and PARSE_DATE("%Y%m%d",event_date) between  DATE_ADD(CURRENT_DATE(), INTERVAL -90 DAY)  and DATE_ADD(CURRENT_DATE(), INTERVAL -61 DAY)) 
                                
                              
and user_pseudo_id in( SELECT 
 user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` temp1
WHERE  event_name<>'user_engagement'
        and PARSE_DATE("%Y%m%d",event_date) between DATE_ADD(CURRENT_DATE(), INTERVAL -60 DAY)  and DATE_ADD(CURRENT_DATE(), INTERVAL -31 DAY) and not exists( SELECT 
 user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` temp2
WHERE  temp1.user_pseudo_id=temp2.user_pseudo_id and  event_name='user_engagement'
        and PARSE_DATE("%Y%m%d",event_date) between DATE_ADD(CURRENT_DATE(), INTERVAL -60 DAY)  and DATE_ADD(CURRENT_DATE(), INTERVAL -31 DAY) )     
 
and user_pseudo_id in(SELECT 
user_pseudo_id
FROM 
     `map-project-refactor.analytics_174510887.events_*` 
WHERE  event_name='user_engagement'
        and  PARSE_DATE("%Y%m%d",event_date) >= DATE_ADD(CURRENT_DATE(), INTERVAL -30 DAY)  ))  
        

</pre>

</details>  

