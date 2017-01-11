# Output The GUI

We have provided two ways of getting a GUI. Either a form or a list. I will take you through how to add more as well.

# Form

To create a form element, we need to start by creating the factory.
        
     GuiFactory factory = GuiFactory.INSTANCE;

Now we need to specify which type of view we would like to use. For form, we need to use the GUIEnum, FORM constant.

     Gui  gui = factory.createGui(GuiTypes.FORM.name());

And finally, we need to write the view with the following line of code:

      gui.write();

# List

We will use the exact same code as above, except that now, we will use the GUIEnum, LIST constant to create the view.

To create a form element, we need to start by creating the factory.

      GuiFactory factory = GuiFactory.INSTANCE;

Now we need to specify which type of view we would like to use. For List, we need to use the GUIEnum, LIST constant.

      Gui  gui = factory.createGui(GuiTypes.LIST.name());

And finally, we need to write the view with the following line of code:

      gui.write();
