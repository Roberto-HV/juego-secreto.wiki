Welcome to the juego-secreto wiki!
Scaffold-DbContext "server=ROBERTOHV\MSSQLSERVER01; database=MVCCRUD; integrated security=true; TrustServerCertificate=True" Microsoft.EntityFrameworkCore.SqlServer -OutPutDir Models


builder.Services.AddDbContext<MvccrudContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("conexion")));
