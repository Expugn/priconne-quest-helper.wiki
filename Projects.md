<img src="images/projects/1.PNG" alt="Projects tab" width="400"><br>

The `Projects` tab is where you can save different combinations of items
to easily load or remove them from the `Requested Items` category.

The `Projects` tab also has controls for the `Blacklist`, which is the
list of items to be grayed out to mark that you have enough of that
item.

-----

##### Projects Usage

1) Choose whatever items you need to complete a project via the `Items`
or `Presets` tab.
2) To the right of `Project Name:`, input whatever name you want for
this specific project
    * :information_source: A name like `Hatsune [Rank 1 - 7]` is a good
    choice so you know what specifically the project is for.
    * :warning: If you don't provide a name, the project will use
    `Untitled` by default.<br>If `Untitled` is already used, it will
    use `Untitled (1)` and so on.
3) Click `Save Project`, your project is now saved and can be selected
in the `Select Saved Project:` drop-down list.
4) If the page is reloaded or the item tables are cleared, you can bring
back your project info by selecting it in the `Select Saved Project:`
drop-down list and clicking the `Load Project` button.

-----

##### Overwriting Projects

If you made a mistake when you saved a project, you can overwrite
the data instead of deleting the project and saving it again.

1) Make any corrections you have to the project.
2) Input the name of the project you want to overwrite to the text field 
to the right of `Project Name:`
    * :information_source: You can also have the project name 
    automatically get inputted if you select it in the drop-down list
    to the right of `Select Saved Project:` and clicking the 
    `Load Project` button.
        * :warning: Obviously, doing this isn't recommended if you've 
        already made your changes to the item table since it will 
        overwrite any changes you've made.
3) Click `Save Project`. The project with the same name should now be
overwritten with the new data.

-----

##### Deleting Projects

1) Select the project you want to delete in the drop-down list to the
right of `Select Saved Project:`.
2) Click `Delete Project`. The project you selected should now be
removed from memory.

-----

##### Adding and Subtracting Project Items

`Add Project Items` and `Subtract Project Items` is a good way to easily
add or remove a project's items from the item table.

`Add Project Items` will add one set of the selected saved project.

`Subtract Project Items` will remove one set of the selected saved
project.

1) Select the project you want to add or subtract in the drop-down list
to the right of `Select Saved Project:`.
2) Click `Add Project Items` or `Subtract Project Items`, the project
data should be added or subtracted from the item table accordingly.

:warning: `Add Project Items` and `Subtract Project Items` will be
disabled if  `[All Projects...]` is the currently selected project.

-----

##### Prioritizing and Deprioritizing Projects

`Prioritize Project` and `Deprioritize Project` helps increase the 
`Quest Score` that certain items give which in return **would place a 
quest with prioritized items higher *if sorting quest score by 
descending.***

Any item saved in the project will have their quest score modified.<br>
Their quest score is multiplied by `x2.0`.

If an item's value is worth `1.0` Quest Score, they would be worth `2.0` 
if they exist in a prioritized project.

After prioritizing a project, there will be a `[★]` to the left of their 
name to help indicate that they are a prioritized project.

Items that are prioritized will also flash red in the 
`Recommended Quests` category.

If a project is prioritized, they will also be prioritized if data is
exported and imported.

-----

##### Completing Projects

`Complete Project` is just a shortcut for deleting the project and 
removing any of the items that were in it from the blacklist.

If a project's items are all blacklisted, there will be a `[✔]` to the 
left of the project's name to help indicate that they are "completed".

If a completed project is selected, the `Complete Project` button will 
be enabled.

~~Activating the `Complete Project` button will remove all of its items 
from the blacklist so that item amounts can be rechecked and re-disabled 
if needed.~~<br>
As of `[2.28.2] - 2022-07-25`, this button functionality has been moved.

:warning: The blacklist is **NOT** saved if you complete a project. This 
means that if you refresh the page/load the saved blacklist, the 
blacklist changes made from completing a project will be lost.<br>
**Make sure to save the blacklist if you want to retain these changes.**

<img src="images/projects/2.PNG" alt="Projects tab" width="400"><br>
As of `[2.28.2] - 2022-07-25`, the `Complete Project` button has been
changed to now open a modal. In this modal, you can view a project's
requested items and required ingredients. Clicking on an requested item
will "partially complete" the project, reducing the amount by `1` and
using items from your inventory. Blacklisted ingredients are ignored and
will not be consumed with this method. Compared to a full completion,
a partial completion will not remove the blacklist status of an item.

The `Complete Project` button in this modal will perform a full
completion of a project.

-----

##### Loading All Projects

It is possible to view all your projects if you have multiple projects 
saved.

1) Select `[All Projects...]` in the drop-down list to the right of
`Select Saved Project:`.
2) Click `Load Project`. All your project data should now be loaded into
the item tables. 

-----

##### Deleting All Projects

If you wish to start from scratch or completed all your projects:

1) Select `[All Projects...]` in the drop-down list to the right of
`Select Saved Project`.
2) Click `Delete Project`. All your project data should now be deleted.

-----

##### Clear Item Tables

`Clear Item Tables` is a way to get rid of all your selected items if
you wish without having to reload the page.

-----

##### Blacklist

The `Blacklist` is the list of disabled items. It is helpful for marking 
which item you have enough of.

You can add items to the blacklist by clicking on any ingredient in the
`Required Ingredients` category.

The blacklist is also loaded automatically when the web page is loaded.

If any change is made by selecting items via the `Items` tab, the
required ingredients for the items modified will automatically be
re-enabled if they are disabled.

Unlike projects, there is only one universal blacklist due to the
variability.

##### Blacklist Options

* `Save Blacklist` saves whatever is currently in the disabled items
list. You should save the blacklist whenever you make some progress
in completing your projects.
* `Load Saved Blacklist` loads the saved blacklist. It is useful if you
made a mistake or if you accidentally cleared the blacklist. Hovering
over the button will display whatever is saved in the blacklist.
* `Clear Blacklist` re-enables anything that is currently disabled.
If you wish to restore your progress, you can use the 
`Load Saved Blacklist` button to re-disable items.
* `Delete Blacklist` deletes the currently saved blacklist. The 
currently disabled items won't be cleared, but if you refresh the web 
page the blacklist won't be automatically restored.
* `Blacklist Selected Rarities` automatically disables all items under
the specific rarities you selected. 
    * It's much more convenient to use the 
    `Ignore Item Rarity in Recipe` if you want to ignore whole rarities 
    since ingredients can be re-enabled if you make changes in the 
    `Items` tab, but it's useful if you want to still see the rarity and 
    disable a lot of items without clicking through them all.