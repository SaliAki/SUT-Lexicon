# Lexicon
Before running the project, install the following:

- .NET SDK 8.0 (or the required version)
- Docker Desktop
- Git
- JetBrains Rider or Visual Studio (optional but recommended)

Verify the installations:

```bash
dotnet --version
docker --version
docker compose version
git --version
```


# Start Docker Service

```bash
docker compose up -d
```

# Set-up Environmentals

-On the same level as this README.md file, create a .env file and copy this line into it :
JWT_SIGNING_KEY=LexiconSuperSecretKeyThatIsAtLeast32Chars

-Navigate to the backend folder

-Run these commands :

```bash
dotnet user-secrets init
dotnet user-secrets set "Jwt:IssuerSigningKey" "LexiconSuperSecretKeyThatIsAtLeast32Chars"
```

# Run the application

The development team that provided the SUT suggested that for ease of setup the DB should be run through Docker.
Open the docker application and start only the "db" of the Lexicon project.

You will need to run the frontend and backed from two separate terminals.

Open a terminal and navigate to the backend folder.
Run these commands: 

```bash
dotnet build
dotnet run
```

Open a new terminal and navigate to the frontend folder.
Run these commands:


```bash
npm install
npm run dev
```

All parts of the SUT should be running, feel free to explore the page or start running the Automated Testing Repository linked with the SUT.