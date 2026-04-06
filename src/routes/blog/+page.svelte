<script lang="ts">
    import { base } from '$app/paths';
    import { fade, fly } from 'svelte/transition';

    const posts = [
        {
            href: '/blog/posts/post1',
            title: 'Understanding kHz and MHz Units',
            category: 'Basics',
            description: 'Learn the fundamental difference between kilohertz and megahertz and why accurate conversion matters in radio applications.'
        },
        {
            href: '/blog/posts/post2',
            title: 'The Math Behind Conversion',
            category: 'Technical',
            description: 'Explore the exact formulas for converting between kHz and MHz, ensuring precise results every time.'
        },
        {
            href: '/blog/posts/post3',
            title: 'Why Five Decimal Places Matter',
            category: 'Precision',
            description: 'Discover how using exactly five decimal places ensures high precision for RF engineering and signal processing.'
        },
        {
            href: '/blog/posts/post4',
            title: 'Real-Time Bidirectional Conversion',
            category: 'Development',
            description: 'How live updates work when typing in either field, maintaining synchronization without any manual button press.'
        },
        {
            href: '/blog/posts/post5',
            title: 'Practical Uses of Frequency Units',
            category: 'Usage',
            description: 'Common real-world scenarios in audio engineering and wireless systems where this conversion is essential.'
        },
        {
            href: '/blog/posts/post6',
            title: 'Avoiding Common Pitfalls',
            category: 'Tips',
            description: 'Tips for handling large numbers and preventing rounding errors to keep your calculations accurate.'
        },
        {
            href: '/blog/posts/post7',
            title: 'Tools for Engineers & Hobbyists',
            category: 'Workflow',
            description: 'How a fast, client-side converter with instant live updates improves workflow for frequency management.'
        }
    ];
</script>

<svelte:head>
    <title>Blog | kHz to MHz Converter Insights</title>
    <meta name="description" content="Technical guides on frequency conversion, precision techniques, and practical applications." />
</svelte:head>

<div class="container py-5 blog-index" in:fade={{ duration: 600 }}>
    <header class="blog-header text-center mb-5">
        <span class="badge rounded-pill px-3 py-2 mb-3">AXELBASE INSIGHTS</span>
        <h1 class="display-4 fw-bold title-gradient">Frequency Blog</h1>
        <p class="subtitle lead text-muted mx-auto mt-3" style="max-width: 700px;">
            Practical guides and technical explanations to help you master frequency unit conversion with pinpoint accuracy.
        </p>
    </header>

    <div class="posts-grid">
        {#each posts as post, i}
            <div in:fly={{ y: 20, delay: i * 100, duration: 800 }}>
                <a href="{base}{post.href}" class="card post-card h-100 text-decoration-none">
                    <div class="card-body d-flex flex-column p-4">
                        <div class="category-tag mb-3">{post.category}</div>
                        <h2 class="post-title h5 fw-bold">{post.title}</h2>
                        <p class="post-description flex-grow-1">{post.description}</p>
                        <div class="read-more-wrapper mt-auto">
                            <span class="read-more">Read Article</span>
                            <div class="arrow-circle">→</div>
                        </div>
                    </div>
                </a>
            </div>
        {/each}
    </div>
</div>

<style>
    .blog-index {
        padding-top: 3rem;
        padding-bottom: 5rem;
    }

    .title-gradient {
        background: linear-gradient(45deg, var(--brand-green, #00b894), #0984e3);
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
    }

    .badge {
        background: var(--brand-light-green, #e6fffb);
        color: var(--brand-green, #00b894);
        font-weight: 700;
        letter-spacing: 1px;
        font-size: 0.75rem;
    }

    .posts-grid {
        display: grid;
        grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
        gap: 2rem;
    }

    .post-card {
        border-radius: 24px !important;
        background: white;
        border: 1px solid rgba(0, 0, 0, 0.03) !important;
        box-shadow: 0 10px 30px rgba(0, 0, 0, 0.05);
        transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
    }

    .post-card:hover {
        transform: translateY(-8px);
        box-shadow: 0 20px 40px rgba(0, 184, 148, 0.12) !important;
        border-color: var(--brand-light-green, #e6fffb) !important;
    }

    .category-tag {
        font-size: 0.7rem;
        font-weight: 800;
        text-transform: uppercase;
        color: var(--brand-green, #00b894);
        letter-spacing: 0.5px;
    }

    .post-title {
        color: #2d3436;
        line-height: 1.4;
        margin-bottom: 1rem;
        transition: color 0.3s;
    }

    .post-card:hover .post-title {
        color: var(--brand-green, #00b894);
    }

    .post-description {
        color: #636e72;
        font-size: 0.95rem;
        line-height: 1.6;
    }

    .read-more-wrapper {
        display: flex;
        align-items: center;
        gap: 10px;
        padding-top: 1.5rem;
    }

    .read-more {
        color: #2d3436;
        font-weight: 700;
        font-size: 0.9rem;
    }

    .arrow-circle {
        width: 32px;
        height: 32px;
        background: #f1f2f6;
        border-radius: 50%;
        display: flex;
        align-items: center;
        justify-content: center;
        transition: all 0.3s;
        color: #2d3436;
    }

    .post-card:hover .arrow-circle {
        background: var(--brand-green, #00b894);
        color: white;
        transform: translateX(5px);
    }
</style>