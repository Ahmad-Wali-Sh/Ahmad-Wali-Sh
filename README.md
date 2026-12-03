# Ahmad Wali Sharify

**Full-stack software engineer · Sharify Labs**

> I build software for real operations.

I build business applications from the user interface through the API, database, and deployment. Over 5+ years, my work has included pharmacy inventory and sales, multi-tenant real estate software, a publishing platform, and tools for generating web applications.

**Herat, Afghanistan · UTC+4:30 · Open to international remote engineering roles**

[Portfolio](https://sharifylabs.com/) · [Résumé](https://sharifylabs.com/resume/) · [LinkedIn](https://www.linkedin.com/in/ahmad-wali-sharify-53baa5297) · [Contact](https://sharifylabs.com/contact/)

## Products at Sharify Labs

- [Estate Book](https://sharifylabs.com/work/estate-book/) · Multi-tenant property operations with offline workflows.
- [Medica](https://sharifylabs.com/work/medica/) · Batch-level pharmacy inventory, sales, and returns.
- [AppGen](https://sharifylabs.com/work/appgen/) · A Go tool that generates a React frontend and Express API from one specification.

[Full product catalog](https://sharifylabs.com/products/)

## Code case studies: Built with AppGen

I describe each demo in an `app.yaml` specification: PostgreSQL tables and fields, relationships, workflow rules, and screens. AppGen turns that specification into a React frontend, Express routes, and SQL migrations. These case studies describe the generated apps. The AppGen source repository is private.

### MDF System · From partial-sheet sales to stock movements

Board traders buy whole sheets but also sell halves and thirds. The specification models stock by warehouse and captures conversion rules for partial sheets. The generated sales and sale-line routes apply those conversions when a sale needs pieces from a whole sheet, keeping whole sheets and loose pieces distinct in inventory.

**Code walkthrough:** `app.yaml` → `generated/api/routes/sales.js` and `sale_lines.js` → PostgreSQL migrations.  
[View the MDF demo and product walkthrough](https://sharifylabs.com/mdf/) · [Browse the demo source](https://github.com/Ahmad-Wali-Sh/demo-mdf)

### Oil & Gas Loading · Loading orders and tanker trips

One order can be fulfilled by multiple tanker trips. The specification defines the trip states from issue through unloading, requires a loaded or delivered quantity at the relevant step, and prevents closing an order while trips are still open. AppGen generates the Express transition handlers and React screens for those workflows.

**Code walkthrough:** `app.yaml` → `generated/api/routes/loading_orders.js` and `trips.js` → PostgreSQL migrations.  
[View the Oil & Gas demo and product walkthrough](https://sharifylabs.com/oilgas/) · [Browse the demo source](https://github.com/Ahmad-Wali-Sh/demo-oilgas)

## Engineering case study: ShowPage

I built ShowPage so people can publish a portfolio without maintaining their own website. In Next.js, I separated the editing dashboard from the public profile route. A public profile uses one stable username URL, renders the same portfolio data through a choice of templates, and generates its own metadata for link previews. That lets an author change the look of a portfolio without moving it or rewriting its content.

**Stack:** Next.js, Supabase, Vercel  
[Read the case study](https://sharifylabs.com/work/showpage/) · [View a live profile](https://www.showpage.me/sharify)

## Engineering and teaching

My main stack is **React, Next.js, TypeScript, Django, Node.js/Express, and PostgreSQL**. I’ve deployed a Django-based pharmacy system on a local Windows network and taught full-stack development to around 100 students at Nanonet.

The inventory system, academic portal, and LAN chat repositories are final projects I built with students as part of teaching. [Summaries](https://github.com/Ahmad-Wali-Sh/Summaries) contains my personal programming notes.
