<!-- ===================== HEADER ===================== -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:512BD4,100:61DAFB&height=200&section=header&text=Sakshi%20Sharad%20Pabrekar&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Full%20Stack%20.NET%20Developer&descAlignY=58&descSize=20" width="100%"/>

<a href="https://git.io/typing-svg">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=512BD4&center=true&vCenter=true&width=700&lines=ASP.NET+Core+%7C+Web+API+%7C+React.js+%7C+SQL+Server;Secure+REST+APIs+with+JWT+%26+RBAC;Clean+Architecture+%7C+SOLID+%7C+Design+Patterns;Learning+System+Design+%26+Cloud" alt="Typing SVG" />
</a>

<p>📍 Mumbai, Maharashtra, India</p>

<a href="mailto:pabrekarsakshi08@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://www.linkedin.com/in/sakshi-pabrekar-b53b1422b"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="https://sakshi-portfolio-3urj-afyophc62-sakshipabrekars-projects.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white"/></a>
<a href="https://github.com/sakshipabrekar"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"/></a>

</div>

<br/>

## 👩‍💻 About Me

Full Stack .NET Developer with **1.5+ years** of experience in **C#, ASP.NET Core, Web API, SQL Server, and React.js**. I build secure REST APIs with **Entity Framework Core, JWT authentication, and RBAC**, and responsive web interfaces, with a focus on scalable, maintainable applications.

<table>
<tr>
<td>🔭 <b>Working on</b><br/>MDL website at Netbeans Systems</td>
<td>🌱 <b>Learning</b><br/>Azure · Docker · CI/CD · System Design</td>
<td>💬 <b>Open to</b><br/>.NET & Full Stack opportunities</td>
</tr>
</table>

<br/>

## 💼 Experience

<details open>
<summary><b>Software Developer — Netbeans Systems Limited</b> &nbsp;·&nbsp; <i>Feb 2026 – Present</i></summary>
<br/>

**Client project:** Mazagon Dock Shipbuilders Limited (MDL) website

- 🐞 Resolved **40+ production issues** with C# and ASP.NET Core, improving stability and reducing downtime
- 🔌 Developed and maintained **RESTful APIs** with Entity Framework Core for reliable website–backend data exchange
- ⚡ Optimized **SQL Server queries and stored procedures** for better speed and reliability
- 🤝 Worked with stakeholders to deliver website updates on time and improve content accuracy

</details>

<details open>
<summary><b>Web Developer Intern — Mazagon Dock Shipbuilders Limited (MDL)</b> &nbsp;·&nbsp; <i>Mar 2025 – Feb 2026</i></summary>
<br/>

- ♿ Conducted **WCAG accessibility audits** and fixed **15+ UI issues** using HTML5, CSS3, and JavaScript
- ⚛️ Built **React.js modules** for the Contract Management System (pass registration, renewal, approvals)
- 🔐 Implemented **RBAC for 3 modules** (HR, Safety, Admin)
- 🧩 Contributed to backend features using C#, ASP.NET Core MVC, and SQL Server in an Agile team with Git

</details>

<br/>

## 🛠️ Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🤖 AI Blog Hub
*AI-powered blogging platform*

`ASP.NET Core Web API` `React.js` `SQL Server` `OpenAI API` `JWT` `Swagger`

- **15+ RESTful endpoints**: CRUD, search, filtering, engagement
- **JWT + RBAC** for 3 roles (Admin, Author, User)
- **OpenAI integration**: content generation, SEO suggestions, summarization, grammar enhancement
- Admin dashboard with metrics and optimized **EF Core/LINQ** queries
- Documented and tested with Swagger & Postman

</td>
<td width="50%" valign="top">

### 🛡️ Srijaan Defence Portal
*Defence procurement portal*

`React.js` `ASP.NET Core Web API` `PostgreSQL` `JWT` `Swagger`

- **4+ CRUD modules**: vendors, products, defence platforms, supply orders
- **JWT + RBAC** to secure sensitive procurement data
- **Sync history dashboards** with filtering, status tracking, remarks
- **Normalized schemas**, optimized queries, APIs validated with Postman & Swagger

</td>
</tr>
</table>

<br/>

## 💎 Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=cs,dotnet,react,redux,js,html,css,bootstrap,jquery&perline=9" /><br/>
<img src="https://skillicons.dev/icons?i=mssql,postgres,git,github,postman,swagger,visualstudio,vscode,jira&perline=9" />

</div>

| Area | Skills |
|:--|:--|
| **Languages** | C#, JavaScript (ES6+), SQL |
| **Backend** | .NET 8, ASP.NET Core, MVC, Web API, EF Core, LINQ, Dapper, Dependency Injection, Middleware, Async/Await |
| **Frontend** | React.js, Redux, Hooks, jQuery, Bootstrap, Responsive Design, WCAG Accessibility |
| **Databases** | SQL Server, PostgreSQL, Stored Procedures, Query Optimization, Indexing |
| **API & Security** | REST, Swagger/OpenAPI, JSON, JWT, OAuth 2.0, RBAC, Burp Suite |
| **Tools** | Visual Studio, VS Code, Git, GitHub, SSMS, pgAdmin, IIS, Jira, Postman |

<br/>

## 🧠 Core Computer Science

### 🧱 OOP & Design Principles

| Concept | What I apply |
|:--|:--|
| **4 Pillars of OOP** | Encapsulation, Abstraction, Inheritance, Polymorphism in C# class design |
| **SOLID** | Single responsibility services, interface-based abstractions, Dependency Inversion via ASP.NET Core DI |
| **Design Patterns** | Repository, Dependency Injection, Factory, Singleton, Middleware pipeline |
| **Clean Architecture** | Separation of API, business logic, and data access layers |

```csharp
// Dependency Inversion in practice: controllers depend on abstractions, not implementations
public interface IBlogRepository
{
    Task<Blog?> GetByIdAsync(int id);
    Task<IEnumerable<Blog>> GetAllAsync();
}

public class BlogService(IBlogRepository repo)
{
    public Task<Blog?> GetBlogAsync(int id) => repo.GetByIdAsync(id);
}

builder.Services.AddScoped<IBlogRepository, BlogRepository>();
builder.Services.AddScoped<BlogService>();
```

### 📊 Data Structures & Algorithms

| Category | Topics |
|:--|:--|
| **Linear** | Arrays, Strings, Linked Lists, Stacks, Queues |
| **Non-linear** | Trees, BST, Heaps, Graphs, Hash Tables |
| **Algorithms** | Sorting, Searching, Recursion, Two Pointers, Sliding Window, Dynamic Programming |
| **Analysis** | Time & Space Complexity (Big-O) |

### 🏗️ System Design

| Area | Focus |
|:--|:--|
| **API Design** | RESTful resource modeling, versioning, pagination, validation, consistent error handling |
| **Security** | JWT authentication, OAuth 2.0, role-based access control |
| **Database Design** | Normalization, indexing, query optimization, SQL vs NoSQL trade-offs |
| **Scalability** | Caching, load balancing, stateless services, async processing |
| **Architecture** | Monolith vs Microservices (basics), Clean Architecture |
| **Learning next** | Docker, Azure, CI/CD, message queues, high-level design (HLD) |

<br/>

## 📈 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=sakshipabrekar&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sakshipabrekar&layout=compact&theme=tokyonight&hide_border=true" />

<img src="https://streak-stats.demolab.com?user=sakshipabrekar&theme=tokyonight&hide_border=true" />

</div>

<br/>

## 🎓 Education

| Degree | Institute | CGPA | Year |
|:--|:--|:--:|:--:|
| **B.E. Computer Engineering** | MCT Rajiv Gandhi Institute of Technology, Mumbai | 7.89 / 10 | 2025 |
| **Diploma, Computer Engineering** | Dr. Babasaheb Ambedkar Technological University, Lonere | 8.68 / 10 | 2022 |

<br/>

<div align="center">

### 🤝 Let's Connect

💬 Open to collaborating on **.NET, Web API, and Full Stack** projects.

<a href="https://www.linkedin.com/in/sakshi-pabrekar-b53b1422b"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
<a href="mailto:pabrekarsakshi08@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://sakshi-portfolio-3urj.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-000000?style=for-the-badge&logo=vercel&logoColor=white"/></a>

<br/><br/>

*⭐ "First, solve the problem. Then, write the code."*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:61DAFB,100:512BD4&height=100&section=footer" width="100%"/>

</div>
