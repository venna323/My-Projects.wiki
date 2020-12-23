### New Users
<details>
<summary>
Month
</summary>
<i>Measuring new users between hardcoded dates:
Outputs User Pseudo ID's
</i>

Code:
<pre>
SELECT
  DISTINCT user_pseudo_id
FROM
  `map-project-refactor.analytics_174510887.events*`
WHERE
  event_name='first_open'
  AND event_date>='20201001'
  AND event_date<='20201031'

</pre> 
</details>

