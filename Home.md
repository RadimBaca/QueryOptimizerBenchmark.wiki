## Tags in rewriting_2019.xml

Tags are used to label variants with specific features. In some cases, we use tags to label a pair of variants where some straightforward rewriting is applied. Let us call such tags as a **rewriting tags**.

Now, let us describe the important tags in a detail

* T3A, T3B - rewriting tags. Rewriting rule removes some attributes behind the GROUP BY and use max aggregation function to keep them in the SELECT list. This rewriting is possible only when the removed attributes are functionally dependent on an attribute that is preserved in the GROUP BY list.

    `select id, name from student group id, name`

    `select id, max(name) from student group by id`

* T4A, T4B - rewriting tags. Rewriting transform a query using a dependent subquery into a query with CROSS APPLY