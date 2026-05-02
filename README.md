# terracord

Discord Infrastructure as TypeScript


## Why Terracord?
- No new language, it's typescript
- State in repo, Commit it, diff it, rollback.
- See changes before applying — `terracord plan`

## Commands

```bash
terracord plan      # preview changes
terracord apply     # apply changes
terracord cleanup   # remove orphaned resources
terracord destroy   # delete everything 
```


## Requirements

- Bun 
- Discord bot token
- Bot perms: MANAGE_CHANNELS, MANAGE_ROLES, MANAGE_GUILD, VIEW_CHANNEL

## License

MIT