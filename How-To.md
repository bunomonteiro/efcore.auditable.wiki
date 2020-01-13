# First of all
### Your DbContext needs to inherit from AuditableContext
    public class ChinookContext : AuditableContext { ... }

### Now you'll need to create the Audit table calling InitializeAudit(options) extention method
    try
    {
        using(ChinookContext context = new ChinookContext())
        {
            // just like your DbContext configuration
            context.InitializeAudit(o => o.UseSqlite(@"Data Source=chinook.db;"));
        }
    } catch(Exception ex) { ... }
> Do that only one time. The Startup class is a great place for that.

# Now let's play!
### Into your DbContext add your DbSet and decorate it with [Audited] attribute
    public class ChinookContext : AuditableContext
    {        
        [Audited]
        public DbSet<Artist> Artists { get; set; }
        [Audited]
        public DbSet<Album> Albums { get; set; }
    }
> If you prefer, you can decorate the entity class instead of the DbSet

# That's it!
Now whenever you call the **SaveChanges()** or **SaveChangesAsync()** your decorated DbSets or entity classes will be audited.

    using(ChinookContext context = new ChinookContext())
    {
        Artist artist = new Artist { Name = "OficinaG3" };
        context.Add(artist);

        context.SaveChanges();

        artist.Name = "Oficina G3";
        context.Update(artist);

        Album album = new Album { ArtistId = artist.ArtistId, Title = "Depois da Guerra" };
        context.Add(album);

        context.SaveChanges();

        context.Remove(album);
        context.SaveChanges();
    }
### Result
| Id | Tablename | Action | DateTime | KeyValues | OldValues | NewValues |
|----|-----------|--------|----------|-----------|-----------|-----------|
| 1  | Artist    | Added    | 2020-01-13 19:33:44.4923153 | {"ArtistId":276} |                                             | {"Name":"OficinaG3"}                        |
| 2  | Artist    | Modified | 2020-01-13 19:33:44.711259  | {"ArtistId":276} | {"Name":"OficinaG3"}                        | {"Name":"Oficina G3"}                       |
| 3  | Album     | Added    | 2020-01-13 19:33:44.8758977 | {"AlbumId":348}  |                                             | {"ArtistId":276,"Title":"Depois da Guerra"} |
| 4  | Album     | Deleted  | 2020-01-13 19:33:45.0105142 | {"AlbumId":348}  | {"ArtistId":276,"Title":"Depois da Guerra"} |                                             |