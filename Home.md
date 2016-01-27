Welcome to the angular-morris-chart-wrapper wiki!
This is just a simple wrapper of morris for Angular.js

**Intall via bower:**
bower install angular-morris-chart-wrapper.

**Documentation:**
please refer to the morris.js's documentation ( http://morrisjs.github.io/morris.js/)

**1. Line chart sample:**
`<div 
cda-chart="line"
line-colors='["#31C0BE"]'
pre-units='["$"]'
resize="true"
hide-hover="true"
data='[ { "date": "Aug 2015", "a": "200000.00" }, { "date": "Sep 2015", "a": "200000.00" }, { "date": "Oct 2015", "a": "200000.00" }, { "date": "Nov 2015", "a": "200000.00" }, { "date": "Dec 2015", "a": "199999.00" }, { "date": "Jan 2016", "a": "197578.00" } ]'
xkey='"date"'
ykeys='["a"]'
labels='["Balance"]'
parse-time="false"
>
</div>`

**2. area chart sample:**
`<div 
cda-chart="area"
line-colors='["#31C0BE"]'
pre-units='["$"]'
resize="true"
hide-hover="true"
data='[ { "date": "Aug 2015", "a": "200000.00" }, { "date": "Sep 2015", "a": "200000.00" }, { "date": "Oct 2015", "a": "200000.00" }, { "date": "Nov 2015", "a": "200000.00" }, { "date": "Dec 2015", "a": "199999.00" }, { "date": "Jan 2016", "a": "197578.00" } ]'
xkey='"date"'
ykeys='["a"]'
labels='["Balance"]'
parse-time="false"
>
</div>`

**3. bar chart sample:**
`<div 
cda-chart="bar"
bar-colors='["#31C0BE"]'
pre-units='["$"]'
resize="true"
hide-hover="true"
data='[ { "date": "Aug 2015", "a": "200000.00" }, { "date": "Sep 2015", "a": "200000.00" }, { "date": "Oct 2015", "a": "200000.00" }, { "date": "Nov 2015", "a": "200000.00" }, { "date": "Dec 2015", "a": "199999.00" }, { "date": "Jan 2016", "a": "197578.00" } ]'
xkey='"date"'
ykeys='["a"]'
labels='["Balance"]'
parse-time="false"
>
</div>`

**4. Donut chart sample:**
`<div 
cda-chart="donut"
colors='["#31C0BE"]'
pre-units='["$"]'
resize="true"
hide-hover="true"
data='[ { "date": "Aug 2015", "a": "200000.00" }, { "date": "Sep 2015", "a": "200000.00" }, { "date": "Oct 2015", "a": "200000.00" }, { "date": "Nov 2015", "a": "200000.00" }, { "date": "Dec 2015", "a": "199999.00" }, { "date": "Jan 2016", "a": "197578.00" } ]'
xkey='"date"'
ykeys='["a"]'
labels='["Balance"]'
parse-time="false"
>
</div>`
