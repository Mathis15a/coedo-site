---
layout: blog
title: Blog
description: "Conseils et études de cas sur la création de site web, le référencement et la relation client, par Coedo à Aix-en-Provence."
permalink: /blog/
---

<div class="blog-container">
    <h1>Blog</h1>
    
    <!-- Système de filtrage par catégories -->
    <div class="blog-categories">
        <div class="categories-filter">
            <button class="category-btn active" data-category="all">Tous les articles</button>
            {% assign categories = site.posts | map: "categories" | compact | uniq | sort %}
            {% for category in categories %}
                <button class="category-btn" data-category="{{ category | slugify }}">{{ category }}</button>
            {% endfor %}
        </div>
    </div>
    
    <div class="blog-posts">
        {% for post in site.posts %}
        <article class="blog-post-preview" data-categories="{% for category in post.categories %}{{ category | slugify }} {% endfor %}">
            <h2><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
            <div class="post-meta">
                <time datetime="{{ post.date | date_to_xmlschema }}">
                    {{ post.date | date: "%d/%m/%Y" }}
                </time>
                {% if post.author %}
                <span class="post-author">Par {{ post.author }}</span>
                {% endif %}
                {% if post.categories %}
                <div class="post-categories">
                    {% for category in post.categories %}
                    <span class="category">{{ category }}</span>
                    {% endfor %}
                </div>
                {% endif %}
            </div> 

            <!-- SI BESOIN MODIFICATION CARTE PREVIEW ICI -->
            <a href="{{ post.url | relative_url }}" class="read-more">Lire la suite →</a>
        </article>
        {% endfor %}
    </div>
</div>

<!-- Script pour le filtrage des catégories -->
<script>
document.addEventListener('DOMContentLoaded', function() {
    const categoryButtons = document.querySelectorAll('.category-btn');
    const blogPosts = document.querySelectorAll('.blog-post-preview');
    
    categoryButtons.forEach(button => {
        button.addEventListener('click', function() {
            // Retirer la classe active de tous les boutons
            categoryButtons.forEach(btn => btn.classList.remove('active'));
            
            // Ajouter la classe active au bouton cliqué
            this.classList.add('active');
            
            const selectedCategory = this.getAttribute('data-category');
            
            // Filtrer les articles
            blogPosts.forEach(post => {
                if (selectedCategory === 'all') {
                    post.style.display = 'block';
                } else {
                    const postCategories = post.getAttribute('data-categories');
                    if (postCategories && postCategories.includes(selectedCategory)) {
                        post.style.display = 'block';
                    } else {
                        post.style.display = 'none';
                    }
                }
            });
        });
    });
});
</script> 