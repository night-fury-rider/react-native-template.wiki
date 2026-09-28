Pull the SQLite database from the Android emulator to your desktop:

```bash
adb shell "run-as com.yuvrajpatil.apps.starvault cat /data/data/com.yuvrajpatil.apps.starvault/databases/starvault.db" > ~/Desktop/starvault.db
```

## Open in DBeaver

1. Open DBeaver
2. Click **New Database Connection**
3. Select **SQLite**
4. Browse to `starvault.db` on your Desktop
5. Click **Finish**

Database contents are now browsable via DBeaver.