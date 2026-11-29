<!-- ═══════════════════════════  HERO  ═══════════════════════════ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=slice&color=0:0d1117,40:1a1033,75:ff2e97,100:00f5ff&height=220&section=header&text=RECEP%20ORTA&fontSize=64&fontColor=ffffff&fontAlign=32&fontAlignY=38&rotate=-6&desc=%3C%2F%3E%20End-to-End%20Software%20Engineer&descSize=18&descAlign=32&descAlignY=58&animation=fadeIn" width="100%" alt="Recep Orta" />

<!-- 💻 Terminal açılış sahnesi -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=17&duration=2600&pause=1400&color=00F5FF&vCenter=true&multiline=true&repeat=true&width=620&height=150&lines=%24+ssh+guest%40receporta.dev;%3E+Establishing+secure+connection...+%E2%9C%93;%3E+Access+granted.+Welcome%2C+visitor+%F0%9F%91%8B;%24+cat+mission.txt;%3E+I+turn+complex+business+problems+into+clean+code." alt="Terminal" />

<!-- ⚡ Neon rol döngüsü -->
<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=24&duration=2500&pause=700&color=FF2E97&center=true&vCenter=true&width=700&height=50&lines=.NET+CORE+%E2%80%A2+MICROSERVICES;REACT+%E2%80%A2+TYPESCRIPT;SQL+SERVER+%E2%80%A2+MONGODB+%E2%80%A2+REDIS;CLEAN+ARCHITECTURE+%E2%80%A2+CQRS" alt="Roles" />

<br/>

<!-- 🟢 Durum panosu -->
<img src="https://img.shields.io/badge/STATUS-ONLINE-00f5ff?style=for-the-badge&labelColor=0d1117" />
<img src="https://img.shields.io/badge/MODE-BUILDING_SCALABLE_SYSTEMS-ff2e97?style=for-the-badge&labelColor=0d1117" />
<img src="https://img.shields.io/badge/COFFEE-%E2%98%95_100%25-ffd166?style=for-the-badge&labelColor=0d1117" />

<br/><br/>

<!-- 🔗 Bağlantılar -->
<a href="https://linkedin.com/in/receporta"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=00f5ff" /></a>
<a href="https://github.com/receporta"><img src="https://img.shields.io/badge/GitHub-0d1117?style=for-the-badge&logo=github&logoColor=ff2e97" /></a>
<a href="mailto:eposta@adresiniz.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=00f5ff" /></a>
<img src="https://komarev.com/ghpvc/?username=receporta&label=VISITORS&color=ff2e97&style=for-the-badge&abbreviated=true" />

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00f5ff,50:ff2e97,100:00f5ff&height=2" width="100%" />

<!-- ═══════════════════════════  ABOUT  ═══════════════════════════ -->
## `> whoami`

```csharp
public class RecepOrta : ISoftwareEngineer
{
    public string Role   => "End-to-End Software Engineer";
    public string[] Backend  => new[] { "C#", ".NET Core", "Microservices", "CQRS" };
    public string[] Frontend => new[] { "React", "TypeScript", "Modern UI/UX" };
    public string[] Data     => new[] { "MS SQL Server", "NoSQL", "Query Optimization" };
    public string[] Practices => new[] { "Clean Architecture", "Repository Pattern", "RESTful APIs" };

    public string Mission => "Building scalable, maintainable and robust enterprise solutions.";
}
```

<!-- ═══════════════════════════  STACK  ═══════════════════════════ -->
## `> ls ./tech-stack`

<div align="center">

<img src="https://skillicons.dev/icons?i=cs,dotnet,react,ts,tailwind,docker,rabbitmq,redis,mongodb,azure,git,vscode&perline=12&theme=dark" />

<br/><br/>

| Layer | Technologies |
|:-----:|:-------------|
| 🧠 **Backend** | ![C#](https://img.shields.io/badge/C%23-0d1117?style=flat-square&logo=csharp&logoColor=00f5ff) ![.NET](https://img.shields.io/badge/.NET%20Core-0d1117?style=flat-square&logo=dotnet&logoColor=00f5ff) ![EF Core](https://img.shields.io/badge/EF%20Core-0d1117?style=flat-square&logo=nuget&logoColor=00f5ff) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-0d1117?style=flat-square&logo=rabbitmq&logoColor=00f5ff) |
| 🎨 **Frontend** | ![React](https://img.shields.io/badge/React-0d1117?style=flat-square&logo=react&logoColor=ff2e97) ![TypeScript](https://img.shields.io/badge/TypeScript-0d1117?style=flat-square&logo=typescript&logoColor=ff2e97) ![Tailwind](https://img.shields.io/badge/Tailwind-0d1117?style=flat-square&logo=tailwindcss&logoColor=ff2e97) |
| 🗄️ **Database** | ![SQL Server](https://img.shields.io/badge/MS%20SQL%20Server-0d1117?style=flat-square&logo=microsoftsqlserver&logoColor=00f5ff) ![MongoDB](https://img.shields.io/badge/MongoDB-0d1117?style=flat-square&logo=mongodb&logoColor=00f5ff) ![Redis](https://img.shields.io/badge/Redis-0d1117?style=flat-square&logo=redis&logoColor=00f5ff) |
| ⚙️ **DevOps** | ![Docker](https://img.shields.io/badge/Docker-0d1117?style=flat-square&logo=docker&logoColor=ff2e97) ![Git](https://img.shields.io/badge/Git-0d1117?style=flat-square&logo=git&logoColor=ff2e97) ![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0d1117?style=flat-square&logo=azuredevops&logoColor=ff2e97) |

</div>

<!-- ═══════════════════════════  ARCHITECTURE  ═══════════════════════════ -->
## `> cat architecture.md`

```mermaid
flowchart LR
    A[⚛️ React Client] --> B[🚪 API Gateway]
    B --> C[🔐 Auth Service]
    B --> D[📦 Order Service]
    B --> E[👤 User Service]
    D --> F[(MS SQL Server)]
    E --> G[(MongoDB)]
    D -. events .-> H{{Message Bus}}
    H -.-> E
```

- 🧱 **Clean Architecture**: framework-independent, testable, layered code
- ⚡ **CQRS**: separate read/write models for performance and scale
- 📚 **Repository Pattern**: decoupled data access
- 🌐 **RESTful APIs**: consistent, versioned, well-documented endpoints

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00f5ff,50:ff2e97,100:00f5ff&height=2" width="100%" />

<!-- ═══════════════════════════  CONTRIBUTIONS  ═══════════════════════════ -->
## `> ./run contribution-engine`

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=17&duration=2200&pause=600&color=00F5FF&center=true&vCenter=true&width=720&height=40&lines=%3E+Booting+contribution+engine...;%5B%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%5D+30%25+Fetching+commits...;%5B%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B1%E2%96%B1%E2%96%B1%E2%96%B1%5D+60%25+Rendering+heatmap...;%5B%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B1%E2%96%B1%5D+85%25+Releasing+the+snake...;%5B%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%E2%96%B0%5D+100%25+740%2B+contributions+loaded+%E2%9C%93" alt="Loading" />

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/receporta/receporta/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/receporta/receporta/output/github-snake.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/receporta/receporta/output/github-snake-dark.svg" width="100%" />
</picture>

<br/><br/>

<img src="https://raw.githubusercontent.com/receporta/receporta/main/profile-3d-contrib/profile-night-rainbow.svg" alt="3D Contributions" width="100%" />

<br/><br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=receporta&bg_color=0d1117&color=00f5ff&line=ff2e97&point=ffffff&area=true&area_color=ff2e97&hide_border=true&custom_title=Contribution%20Pulse" width="100%" />

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00f5ff,50:ff2e97,100:00f5ff&height=2" width="100%" />

<!-- ═══════════════════════════  CURRENTLY  ═══════════════════════════ -->
## `> tail -f now.log`

- 🔭 Working on distributed microservice systems with **.NET Core**
- 🌱 Deepening knowledge in **event-driven architecture** and **cloud-native** patterns
- 💬 Ask me about **C#, .NET, React, SQL Server, Microservices**
- ⚡ Fun fact: I love turning complex business problems into clean code

<!-- ═══════════════════════════  FOOTER  ═══════════════════════════ -->
<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3000&pause=1000&color=FF2E97&center=true&vCenter=true&width=500&lines=%24+exit;%3E+Thanks+for+visiting.+Let's+build+something+great+%F0%9F%9A%80" alt="Exit" />

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00f5ff,50:ff2e97,100:0d1117&height=120&section=footer&animation=twinkling" width="100%" alt="Footer" />

</div>
