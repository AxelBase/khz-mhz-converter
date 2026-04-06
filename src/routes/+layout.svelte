<script lang="ts">
    import "../app.css";
    import { base } from '$app/paths';
    import { fly } from 'svelte/transition';
    
    const currentYear = new Date().getFullYear();
    let isDropdownOpen = false;
    
    function toggleDropdown() { isDropdownOpen = !isDropdownOpen; }
    function closeDropdown() { isDropdownOpen = false; }
    
    function clickOutside(node: HTMLElement) {
        const handleClick = (event: MouseEvent) => {
            if (node && !node.contains(event.target as Node)) {
                node.dispatchEvent(new CustomEvent('click_outside'));
            }
        };
        document.addEventListener('click', handleClick, true);
        return {
            destroy() { document.removeEventListener('click', handleClick, true); }
        };
    }
</script>

<header class="custom-navbar sticky-top bg-white shadow-sm">
    <nav class="container d-flex justify-content-between align-items-center py-3">
        <div class="d-flex align-items-center gap-3">
            <a href="{base}/" class="d-flex align-items-center text-decoration-none">
                <img src="{base}/AxelLab-Logo.ico" alt="Logo" class="logo-img me-2" />
                <span class="brand-text">AxelBase</span>
            </a>

            <div class="position-relative" use:clickOutside on:click_outside={closeDropdown}>
                <button 
                    class="coffee-btn d-flex align-items-center gap-2"
                    on:click={toggleDropdown}
                >
                    <span class="d-none d-md-inline">Buy me a Coffee</span>
                </button>

                {#if isDropdownOpen}
                    <div class="coffee-dropdown" transition:fly={{ y: 10, duration: 300 }}>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
                            <span class="amt">$3</span> <span>1 Coffee</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
                            <span class="amt">$5</span> <span>2 Coffees</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" on:click={closeDropdown}>
                            <span class="amt">$10</span> <span>3 Coffees</span>
                        </a>
                        <a href="https://buymeacoffee.com/axelbase" target="_blank" class="special-link" on:click={closeDropdown}>
                            Custom Amount
                        </a>
                        <a href="bitcoin:bc1q3p0e6vt492m4w4fpz5m2cl4zcfuqqkgaj6myc9" class="special-link crypto" on:click={closeDropdown}>
                            Bitcoin
                        </a>
                    </div>
                {/if}
            </div>
        </div>

        <ul class="nav-links d-none d-lg-flex align-items-center gap-4 m-0 list-unstyled">
            <li><a href="{base}/">Home</a></li>
            <li><a href="{base}/#about">About</a></li>
            <li><a href="{base}/#how-to-use">How to use</a></li>
            <li><a href="{base}/#faq">FAQ</a></li>
            <li><a href="{base}/blog" class="blog-pill">Blog</a></li>
        </ul>
    </nav>
</header>

<main>
    <slot />
</main>

<footer class="custom-footer mt-auto py-4">
    <div class="container d-flex flex-column flex-md-row justify-content-between align-items-center">
        <p class="m-0">© {currentYear} <strong>AxelBase</strong> Markdown to HTML Converter</p>
        <div class="footer-links d-flex gap-4">
            <a href="{base}/privacy">Privacy Policy</a>
            <a href="{base}/terms">Terms & Conditions</a>
        </div>
    </div>
</footer>

<style>
    .logo-img { height: 42px; transition: var(--transition-smooth); }
    .logo-img:hover { transform: rotate(15deg) scale(1.1); }

    .brand-text {
        font-weight: 700;
        font-size: 1.5rem;
        color: var(--brand-green);
        letter-spacing: -0.5px;
    }

    .coffee-btn {
        background: var(--brand-green);
        color: white;
        border: none;
        padding: 8px 20px;
        border-radius: 50px;
        font-weight: 600;
        font-size: 0.9rem;
        transition: var(--transition-smooth);
        box-shadow: 0 4px 15px rgba(0, 184, 148, 0.3);
    }

    .coffee-btn:hover {
        background: var(--brand-green-hover);
        transform: scale(1.05);
    }

    .coffee-dropdown {
        position: absolute;
        top: 120%;
        left: 0;
        width: 220px;
        background: white;
        border-radius: 20px;
        box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        padding: 10px;
        z-index: 1000;
        border: 1px solid rgba(0,0,0,0.05);
    }

    .coffee-dropdown a {
        display: flex;
        justify-content: space-between;
        padding: 10px 15px;
        color: var(--brand-dark);
        text-decoration: none;
        border-radius: 12px;
        transition: 0.2s;
        font-size: 0.9rem;
    }

    .coffee-dropdown a:hover {
        background: var(--brand-light-green);
        color: var(--brand-green);
    }

    .amt { font-weight: 700; color: var(--brand-green); }

    .special-link {
        border-top: 1px solid #eee;
        margin-top: 5px;
        font-weight: 600;
        justify-content: center !important;
    }

    .nav-links a {
        text-decoration: none;
        color: #636e72;
        font-weight: 600;
        transition: 0.3s;
    }

    .nav-links a:hover { color: var(--brand-green); }

    .blog-pill {
        background: var(--brand-light-green);
        color: var(--brand-green) !important;
        padding: 5px 15px;
        border-radius: 50px;
    }

    .custom-footer {
        background: white;
        border-top: 1px solid #eee;
        color: #636e72;
    }

    .footer-links a {
        color: #636e72;
        text-decoration: none;
        font-size: 0.85rem;
    }

    .footer-links a:hover { color: var(--brand-green); }
</style>