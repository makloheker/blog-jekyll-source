---
layout: default
title: ALL PROJECTS // ARCHIVES
permalink: /project/
---

<div class="max-w-6xl mx-auto py-10">

    <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12 border-b border-slate-200 dark:border-cyber-primary/30 pb-8 transition-colors">
        <div>
            <div class="flex items-center gap-2 mb-2">
                <span class="w-3 h-3 bg-cyber-primary rounded-full animate-pulse"></span>
                <span class="text-xs font-mono text-slate-500 font-bold tracking-widest">SYSTEM_LOGS</span>
            </div>
            <h1 class="text-4xl md:text-5xl font-bold font-mono text-slate-900 dark:text-white mb-4 transition-colors">
                PROJECT_ARCHIVES
            </h1>
            <p class="text-slate-600 dark:text-slate-400 max-w-xl leading-relaxed">
                Kumpulan dokumentasi, tools, dan eksperimen keamanan siber.
                Semua data disinkronisasi langsung dari repositori GitHub.
            </p>
        </div>

        <div class="text-right hidden md:block">
            <span class="block text-4xl font-bold font-mono text-slate-900 dark:text-white transition-colors">
                {{ site.projects.size }}
            </span>
            <span class="text-xs font-mono text-cyber-primary">TOTAL_ENTRIES</span>
        </div>
    </div>

    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">

        {% for project in site.projects %}
        <a href="{{ project.url | relative_url }}" class="group relative flex flex-col h-full bg-white dark:bg-[#0d1117] border border-slate-200 dark:border-slate-800 rounded-lg overflow-hidden hover:border-cyber-primary dark:hover:border-cyber-primary transition-all duration-300 shadow-sm hover:shadow-lg hover:-translate-y-1">

            <div class="relative h-48 w-full overflow-hidden border-b border-slate-100 dark:border-slate-800">

                {% if project.image %}
                    <img src="{{ project.image | relative_url }}" alt="{{ project.title }}" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-500 group-hover:scale-105">
                {% else %}
                    <img src="https://placehold.co/600x400/0f172a/0ea5e9?text={{ project.title | url_encode }}" alt="Preview" class="w-full h-full object-cover grayscale group-hover:grayscale-0 transition-all duration-500 group-hover:scale-105">
                {% endif %}

                <div class="absolute inset-0 bg-[linear-gradient(transparent_50%,rgba(0,0,0,0.5)_50%)] bg-[length:100%_4px] opacity-10 pointer-events-none"></div>

                <div class="absolute inset-0 flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity bg-black/40 backdrop-blur-sm">
                    <span class="px-4 py-2 border border-cyber-primary text-cyber-primary font-mono text-xs font-bold bg-black/80 rounded">
                        ACCESS_DATA
                    </span>
                </div>
            </div>

            <div class="p-6 flex-1 flex flex-col">

                <h3 class="text-xl font-bold font-mono text-slate-900 dark:text-white group-hover:text-cyber-primary transition-colors mb-2">
                    {{ project.title }}
                </h3>

                <p class="text-sm text-slate-600 dark:text-slate-400 mb-4 line-clamp-3 flex-1">
                    {{ project.description }}
                </p>

                <div class="flex flex-wrap gap-2 mt-auto pt-4 border-t border-slate-100 dark:border-slate-800">
                    {% for stack in project.stacks limit:3 %}
                    <span class="text-[10px] font-mono px-2 py-1 rounded bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 border border-slate-200 dark:border-slate-700">
                        #{{ stack | downcase }}
                    </span>
                    {% endfor %}
                    {% if project.stacks.size > 3 %}
                    <span class="text-[10px] font-mono px-2 py-1 text-slate-400">
                        +{{ project.stacks.size | minus: 3 }}
                    </span>
                    {% endif %}
                </div>
            </div>
        </a>
        {% endfor %}

    </div>

    {% if site.projects.size == 0 %}
    <div class="text-center py-20 border border-dashed border-slate-700 rounded-lg bg-slate-900/20">
        <svg class="w-16 h-16 mx-auto text-slate-600 mb-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20 13V6a2 2 0 00-2-2H6a2 2 0 00-2 2v7m16 0v5a2 2 0 01-2 2H6a2 2 0 01-2-2v-5m16 0h-2.586a1 1 0 00-.707.293l-2.414 2.414a1 1 0 01-.707.293h-3.172a1 1 0 01-.707-.293l-2.414-2.414A1 1 0 006.586 13H4"></path></svg>
        <h3 class="text-xl font-mono text-slate-400">NO_DATA_FOUND</h3>
        <p class="text-sm text-slate-600">Database project kosong. Silakan tambahkan file di folder _projects.</p>
    </div>
    {% endif %}

</div>
