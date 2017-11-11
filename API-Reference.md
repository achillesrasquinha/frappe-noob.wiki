### API Reference
#### DocType
<p align="justify">
    <a href="https://github.com/frappe/frappe">frappe</a> provides you DocTypes, an object to perform CRUD functionalities to your data. A DocType is an object which defines your data. Each DocType maps to a single table within your database with the name <code>tab[DocType Name]</code>.
</p>

* Each DocType inherits from a parent Python class `frappe.model.document.Document`.
* Each `Name` field corresponds to a database field.
* You can also query directly into the database using our `frappe.db` instance.

To create a new **DocType**, head over to your desk and create a DocType as follows:

![](http://g.recordit.co/AY6CWagTDH.gif)

<p align="justify">
     A DocType is created within a Python module (you could create it within a default module - as long as it fits the domain) or create a module of your own. On clicking <code>Save</code>, head over to project folder and you'll see the following:
</p>

```console

```





```python
>>> doc = frappe.new_doc('Person')
```