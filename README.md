<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mihreteab Niguse | Portfolio</title>
    <style>
        :root {
            --bg: #0f172a;
            --card: #1e293b;
            --accent: #38bdf8;
            --text: #f8fafc;
            --text-muted: #94a3b8;
            --border: #334155;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: system-ui, -apple-system, sans-serif;
        }

        body {
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.5;
            padding: 2rem 1rem;
        }

        .container {
            max-width: 650px;
            margin: 0 auto;
        }

        /* Header Section */
        header {
            text-align: center;
            padding: 2rem 0;
            border-bottom: 1px solid var(--border);
        }

        h1 {
            font-size: 2.2rem;
            margin-bottom: 0.5rem;
        }

        .id-badge {
            display: inline-block;
            background: rgba(56, 189, 248, 0.1);
            color: var(--accent);
            padding: 0.3rem 0.7rem;
            border-radius: 6px;
            font-weight: 600;
            font-size: 0.9rem;
            margin-bottom: 1rem;
        }

        .subtitle {
            color: var(--text-muted);
            font-size: 1.1rem;
        }

        /* Main Content */
        section {
            padding: 2rem 0;
            border-bottom: 1px solid var(--border);
        }

        h2 {
            font-size: 1.3rem;
            color: var(--accent);
            text-transform: uppercase;
            letter-spacing: 0.5px;
            margin-bottom: 1rem;
        }

        p {
            color: var(--text-muted);
            font-size: 1rem;
        }

        /* Project List */
        .project-item {
            margin-bottom: 1rem;
        }

        .project-item:last-child {
            margin-bottom: 0;
        }

        .project-title {
            font-weight: 600;
            color: var(--text);
        }

        /* Skills Tags */
        .tags {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
        }

        .tag {
            background: var(--card);
            border: 1px solid var(--border);
            padding: 0.4rem 0.8rem;
            border-radius: 6px;
            font-size: 0.85rem;
        }

        footer {
            text-align: center;
            padding-top: 2rem;
            color: var(--text-muted);
            font-size: 0.85rem;
        }
    </style>
</head>
<body>

    <div class="container">
        <!-- Header -->
        <header>
            <h1>Mihreteab Niguse</h1>
            <div class="id-badge">ID: 8772-16</div>
            <p class="subtitle">Computer Science Student</p>
        </header>

        <!-- About Section -->
        <section>
            <h2>About Me</h2>
            <p>I focus on systems-level programming and scalable AI infrastructure. I enjoy exploring how hardware maps to software optimizations, from low-level architecture to distributed vector databases.</p>
        </section>

        <!-- Projects Section -->
        <section>
            <h2>Key Academic Projects</h2>
            <div class="project-item">
                <div class="project-title">Vector Database Benchmarking</div>
                <p>Comparative analysis evaluating indexing performance, latency, and throughput between Pinecone and Weaviate at scale.</p>
            </div>
            <div class="project-item" style="margin-top: 1rem;">
                <div class="project-title">Computer Graphics Logic</div>
                <p>Implementation of 3D transformation matrices covering translation, rotation, scaling, and surface modeling.</p>
            </div>
        </section>

        <!-- Skills Section -->
        <section>
            <h2>Technical Skills</h2>
            <div class="tags">
                <span class="tag">x86 Assembly</span>
                <span class="tag">Systems Architecture</span>
                <span class="tag">Vector Databases</span>
                <span class="tag">Computer Graphics</span>
            </div>
        </section>

        <!-- Footer -->
        <footer>
            <p>&copy; 2026 Mihreteab Niguse. All rights reserved.</p>
        </footer>
    </div>

</body>
</html>
