### Retained users
<details>
<summary>
Month
</summary>
<i>Measuring retained users by monthly basis:
Outputs User Pseudo ID's
</i>


Code:
<pre>
with Active_X as (select  
                   distinct user_pseudo_id
               from 
                   `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name='user_engagement' 
               and PARSE_DATE("%Y%m%d",event_date) between '2020-09-01' and '2020-09-30' /*x month dates'*/
               and temp1.user_pseudo_id in (select 
                                                      distinct user_pseudo_id 
                                                from 
                                                     `map-project-refactor.analytics_174510887.events_*` temp2 
                                                where temp1.user_pseudo_id=temp2.user_pseudo_id and 
                                                event_name='first_open'
                                                and PARSE_DATE("%Y%m%d",event_date) between '2020-09-01' and '2020-09-30' )),/*x month dates'*/

Active_X1 as (select
                 distinct user_pseudo_id
           from 
                `map-project-refactor.analytics_174510887.events_*` 
           where event_name='user_engagement' 
                 and PARSE_DATE("%Y%m%d",event_date) between '2020-10-01' and '2020-10-31'  )  /*x+1 month dates' */
                 /*x+1 month dates'*/

select
      Active_X.user_pseudo_id as Retained
from 
    Active_X
where Active_X.user_pseudo_id in (select
                                     Active_X1.user_pseudo_id from Active_X1)

</pre> 
</details>

<details>
<summary>
Week
</summary>

<i>Measuring retained users by weekly basis:
Outputs User Pseudo ID's
</i>


Code:
<pre>
with Active_X as (select  
                   distinct user_pseudo_id
               from 
                   `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name='user_engagement' 
               and PARSE_DATE("%Y%m%d",event_date) between '2020-10-25' and '2020-10-31' /*x week dates'*/
               and temp1.user_pseudo_id in (select 
                                                      distinct user_pseudo_id 
                                                from 
                                                     `map-project-refactor.analytics_174510887.events_*` temp2 
                                                where temp1.user_pseudo_id=temp2.user_pseudo_id and 
                                                event_name='first_open'
                                                and PARSE_DATE("%Y%m%d",event_date) between '2020-10-25' and '2020-10-31' )),/*x week dates'*/

Active_X1 as (select
                 distinct user_pseudo_id
           from 
                `map-project-refactor.analytics_174510887.events_*` 
           where event_name='user_engagement' 
                 and PARSE_DATE("%Y%m%d",event_date) between '2020-11-01' and '2020-11-07'  )  /*x+1 week dates' */
                 /*x+1 month dates'*/

select
      Active_X.user_pseudo_id as Retained
from 
    Active_X
where Active_X.user_pseudo_id in (select
                                     Active_X1.user_pseudo_id from Active_X1)

</pre> 
</details>



<details>
<summary>
Day
</summary>

<i>Measuring retained users by daily basis:
Outputs User Pseudo ID's
</i>


Code:
<pre>
with Active_X as (select  
                   distinct user_pseudo_id
               from 
                   `map-project-refactor.analytics_174510887.events_*` temp1
               where event_name='user_engagement' 
               and PARSE_DATE("%Y%m%d",event_date)  = '2020-11-11'  /*x month dates'*/
               and temp1.user_pseudo_id in (select 
                                                      distinct user_pseudo_id 
                                                from 
                                                     `map-project-refactor.analytics_174510887.events_*` temp2 
                                                where temp1.user_pseudo_id=temp2.user_pseudo_id and 
                                                event_name='first_open'
                                                and PARSE_DATE("%Y%m%d",event_date)  = '2020-11-11'  )),/*x month dates'*/

Active_X1 as (select
                 distinct user_pseudo_id
           from 
                `map-project-refactor.analytics_174510887.events_*` 
           where event_name='user_engagement' 
                 and PARSE_DATE("%Y%m%d",event_date) = '2020-11-12'  )  /*x+1 month dates' */
                 /*x+1 month dates'*/

select
      Active_X.user_pseudo_id as Retained
from 
    Active_X
where Active_X.user_pseudo_id in (select
                                     Active_X1.user_pseudo_id from Active_X1)


</pre> 
</details>


