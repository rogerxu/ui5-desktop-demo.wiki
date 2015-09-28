Switch Sub View
=====================

Select Sub View
--------------------

Refresh Sub View
---------------------

Always refresh sub view after switch

```javascript
changeViewType: function(viewType) {
	// ... load sub view

	// refresh data in sub view
	var subViewController = subView.getController();
	subViewController.refresh();
}
```