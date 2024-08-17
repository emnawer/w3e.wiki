
# Releases
Release candidate v1.0-rc1: Released

Release candidate 1.0-rc2 changes: Released
* fix: remove NodeJS/browser check: typeof document == "undefined".
* fix: remove private “document load” checks from functions. 
* fix: remove opacity from header and footer tags.
* fix: remove `w3e-content` merge property with `w3-content`, max-width is now 1100px instead of 980px.
* BREAKING CHANGE: Now must use ready() manually to check if DOM is ready before calling “w3e” JavaScript functions.
* BREAKING CHANGE: `w3-content` will not have 10px padding to the sides.

Release candidate v1.0-RC3 changes: Released
    
* feat: Replacing the planned 1.0.0-rc2.1 patch due to unplanned changes.
* feat: The `w3-dropdown-hover` is replaced with the `w3-dropdown-click class`, and `w3-dropdown-hover` may be deprecated in future releases.
* feat: Adding unplanned feature, `panels()` function to support `w3-panel` class.                                                            
* feat: Adding unplanned feature, `show()` and `hide()` functions, to show and hide HTML elements.
* fix: adding the missing `modals()` function.
* fix: adding the missing `dropdowns()` function.


# Future 
### Upcoming JS components:
* Scroll Progress
* Scroll-driven animation
* Loading indicator
### Upcoming CSS enhancements:
* Background gradient style
* Parallax
* Banner
* Advertisement
