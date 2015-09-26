Routing
======================

### Visit via URL

1. URL hash changed
2. Router load target view
3. Target view executes onRouteMatched callback, set selected key in Shell workset items

### Select a Shell workset item

1. Shell selectWorksetItem event handler, run `router.navTo(routeName)`
2. Router changes URL hash
2. Router load target view
3. Target view executes onRouteMatched callback, set selected key in Shell workset items