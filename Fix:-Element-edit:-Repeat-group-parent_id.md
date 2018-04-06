By: Sophist

This (hopefully) fixes an issue whereby if you create a repeat group and then edit the parent_id element to e.g. set access levels, then when you saved the element it would try to convert it to an SQL TEXT field.