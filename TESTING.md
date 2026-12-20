# Testing a release

Thank you for testing. This takes about an hour, most of it waiting. Use a
spare machine and drives with nothing on them you need: a test may erase them.

When you are done, open a **Test report** on
[JhyalOS/JhyalOS](https://github.com/JhyalOS/JhyalOS/issues/new/choose) and
say which steps passed. A step that fails is the most useful thing you can
send. Add the support file from step 10 if anything went wrong.

You need: the machine, at least two drives (three is better), a second
computer on the same network, and a few GB of files you have a copy of.

## 1. Install

Follow [Installing](README.md#installing). Write down how long it took and
anything the installer said that you did not understand.

- [ ] It finished, and the machine started again by itself.
- [ ] `http://jhyal.local` opened from the other computer. If it did not,
      try the address shown on the NAS's screen and say so in the report.

## 2. Set it up

Go through first-time setup. Keep the recovery key it gives you.

- [ ] Every drive you put in was listed, with its size.
- [ ] Setup made a pool, and the desktop opened.

## 3. Copy files in

Open the shared folder from the other computer (the guide's
*Shared folders* page says how) and copy a few GB in.

- [ ] The folder opened on the first try.
- [ ] The copy finished. Note the speed your computer showed.

## 4. Get a file back

In **Storage → Folders and snapshots**, open the folder's **Snapshots** and
choose **Take a snapshot now**. Then delete one file from the other computer.
Open the folder in **Files**, press the clock button, pick the snapshot, and
choose **Bring back**.

- [ ] The file came back, the same as before.

(A flex pool keeps no snapshots. If setup made one, skip this step and say so.)

## 5. Pull a drive

Turn the NAS off, take one data drive out, and turn it on again. (If your
machine has hot-swap bays, you can pull it while it runs.)

- [ ] An alert said which drive was missing, by its serial number.
- [ ] The files were still all there.

## 6. Put a drive back

Put a blank drive in, or wipe the one you took out on another computer and
put it back. In **Storage**, choose **Replace** next to the missing drive.

- [ ] The rebuild started, showed progress, and finished.
- [ ] The pool said it was healthy again.

## 7. Install an app

In **App Center**, install one app you would really use, open it, then
uninstall it.

- [ ] It installed, opened, and uninstalled without leaving its icon behind.

## 8. Restart

Restart the NAS from the menu, and wait.

- [ ] Everything came back: the pool, the shared folder, your files.

## 9. Update

Only if the release notes ask for it: install the update they name from
**Control Panel → Updates**.

- [ ] It installed, the NAS restarted, and the new version is shown.

## 10. Anything else

Try whatever you would do with a NAS at home. Then, in
**Control Panel → System**, make a support file. Read it, and attach it to
your report if something went wrong.
