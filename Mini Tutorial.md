# Intro

So, you've just installed `csgo-menu-maker`. If you haven't, no problem! Follow [these steps](https://git.io/fhh5O). I can wait here, it's fine.

You probably came to this page because you aren't completely familiar with the commands needed to run `csgo-menu-maker`. That's totally fine.

# Starting up

Create a workspace for yourself. It doesn't have to be anything special. I use an empty folder for most of mine.

![](assets/mini_tutorial/empty_workspace.png)

Create a new file where your configuration will be stored. You can call it anything you'd like. If you want, you may change the extension to `.yml`, but it does not exactly matter for this. For the purposes of this tutorial, I will call it `test.txt`.

![](assets/mini_tutorial/text_doc_1.png)

![](assets/mini_tutorial/text_doc_2.png)

# Writing the File

Open up `test.txt` (or whatever you called it) in your editor of choice. I use [Notepad++](https://notepad-plus-plus.org/) for most of my editing. Right now, though, I will use regular Notepad.

![](assets/mini_tutorial/text_doc_3.png)

![](assets/mini_tutorial/text_doc_4.png)

For now, just type in this text. We will learn about what it does later.

```yaml
tree:
    Net Graph: debug.netgraph
```

**REMEMBER** to not use the <kbd>Tab</kbd> key when typing the indentation in that snippet. Use four spaces instead.

![](assets/mini_tutorial/text_doc_5.png)

# Setting up the Command Prompt

In order to use the commands that pertain to `csgo-menu-maker`, you will have to use a command prompt window. Here is how you open it.

Recall from the installation guide that to open the command prompt, use the keyboard combination <kbd>Win</kbd> + <kbd>R</kbd>, and type `cmd` in the resulting dialog.

![](assets/mini_tutorial/cmd_open_1.png)

![](assets/mini_tutorial/cmd_open_2.png)

A window looking like this should open:

![](assets/mini_tutorial/cmd_open_3.png)

Here is the tricky part. You will need to change directories into your workspace directory. In order to do this, type `cd ` (with a space after `cd`) into the command prompt. Then, drag and drop your workspace folder to the window.

![](assets/mini_tutorial/cmd_cd_1.png)

![](assets/mini_tutorial/cmd_cd_2.png)

Now, your window should look like this:

![](assets/mini_tutorial/cmd_cd_3.png)

Press <kbd>Enter</kbd> to run the command.

The window should look like this:

![](assets/mini_tutorial/cmd_cd_4.png)

# Generating the config

At the command prompt, type this command:

```
python -m csgomenumaker <name of file>
```

where `<name of file>` is the name of the file you created a few steps ago. So in my case, the command is 

```
python -m csgomenumaker test.txt
```

Therefore, your window should look like this:

![](assets/mini_tutorial/cmd_py_1.png)

Press <kbd>Enter</kbd> to run the command you just typed in.

If you set up the file correctly, you should see this:

![](assets/mini_tutorial/cmd_py_2.png)

This means that your `.cfg` files have been generated correctly. If you see any kind of error, ensure that you set up the `test.txt` file correctly.

