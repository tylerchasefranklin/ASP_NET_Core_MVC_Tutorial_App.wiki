# Troubleshooting & FAQ

## Common Issues

**Q: Build errors after cloning?**  
A: Ensure you have the correct .NET SDK version installed. Run `dotnet --version` to check.

**Q: Database connection issues?**  
A: Verify your connection string and ensure any required local databases are running.

**Q: Port already in use?**  
A: Edit the `launchSettings.json` or stop other processes using the same port.

## General Tips

- Run `dotnet clean` before rebuilding on major changes.
- Use `dotnet ef database update` to apply migrations.

---

If you encounter a new issue, make a note here or open an issue in the repository.