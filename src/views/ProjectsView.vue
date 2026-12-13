<template>
    <main>
        <div class="category-navigation">
            <button 
                v-for="category in categories" 
                :key="category.id"
                :class="['category-btn', { active: currentCategory === category.id }]"
                @click="currentCategory = category.id"
            >
                {{ category.name }}
            </button>
        </div>

        <div v-if="currentCategory === 'games'" class="category-section">
            <section class="project-section">
                <h1>Mouse-controlled Tetris
                    <a href="https://github.com/BoYuHuang1117/Tetris-game" target="_blank" rel="noopener noreferrer">GitHub repository</a>
                </h1>
                <div class="project-details">
                    <section class="story-block">
                        <h2>Why</h2>
                        <p>Classic Tetris is familiar, but controlling it with a cursor creates a different interaction challenge. This project explores whether a familiar game can be made approachable through direct mouse input while preserving responsive game behavior.</p>
                    </section>
                    <section class="story-block">
                        <h2>What</h2>
                        <p>A Tetris game with an adjustable window size and cursor-based play. The GIF demonstrates the interaction and visual behavior without requiring visitors to run the repository.</p>
                    </section>
                    <section class="story-block">
                        <h2>How</h2>
                        <p>The game translates pointer input into Tetris actions while maintaining the expected movement and gameplay loop. The application provides a resizable game window so the interaction remains usable across different screen sizes.</p>
                    </section>
                    <ImageEnlarge src="images/tetris.gif" pos="center"></ImageEnlarge>
                </div>
            </section>
        </div>

        <div v-if="currentCategory === 'ai'" class="category-section">
            <section class="project-section">
                <h1>Mandarin keyword spotting: “Yating Jie” (雅婷姊)
                    <a href="https://github.com/BoYuHuang1117/Audio-Keyword-Spotting-in-Chinese" target="_blank" rel="noopener noreferrer">GitHub repository</a>
                </h1>
                <div class="project-details">
                    <section class="story-block">
                        <h2>Why</h2>
                        <p>Voice assistants are useful only when they can reliably recognize a wake word in real-world conditions. A keyword spotting system must distinguish a short spoken phrase from noise, background speech, and variations in pronunciation without requiring a large, always-on speech recognition pipeline.</p>
                    </section>
                    <section class="story-block">
                        <h2>What</h2>
                        <p>An end-to-end Mandarin keyword spotting prototype that processes raw audio, adds background noise during preprocessing, trains a neural network to classify whether the wake phrase is present, visualizes training loss and sample predictions, and provides a terminal interface for testing the keyword.</p>
                    </section>
                    <section class="story-block">
                        <h2>How</h2>
                        <p>The project uses Python audio preprocessing and a neural network trained on mel-frequency cepstrum coefficient (MFCC) features. Audio is augmented with background noise to expose the model to less-controlled recording conditions. Training output includes loss-versus-epoch information, model parameters, and sample test cases, while a simple terminal UI lets a user provide audio and interact with the trained model.</p>
                    </section>
                    
                    <ImageEnlarge src="images/loss-vs-epoch.png" pos="center"></ImageEnlarge>
                    <ImageEnlarge src="images/sample-audio.png" width=400 height=500 pos="center"></ImageEnlarge>
                    
                    <h2>Model architecture and hyper parameters</h2>
                    <ImageEnlarge src="images/model-detail.png" width=350 height=450 pos="center"></ImageEnlarge>
                    
                    <h2>Usage Instructions</h2>
                    <ul>
                        <li>To play with the app, a simple terminal control version is provided in ./UI folder</li>
                        <li>Install requirements for Python</li>
                        <li>Follow the prompt in terminal</li>
                        <li>Speak out the awakening keyword "Yating Jie" (雅婷姊)</li>
                    </ul>
                </div>
            </section>
        </div>

        <div v-if="currentCategory === 'systems'" class="category-section">
            <section class="project-section">
                <h1>Modified v6 file system
                    <a href="https://github.com/BoYuHuang1117/V6-File-System" target="_blank" rel="noopener noreferrer">GitHub repository</a>
                </h1>
                <div class="project-details">
                    <section class="story-block">
                        <h2>Why</h2>
                        <p>Understanding a file system requires seeing how directories, inode-like metadata, file data, and command-level operations fit together. A conventional file system is difficult to inspect because most of those details are hidden by the operating system.</p>
                    </section>
                    <section class="story-block">
                        <h2>What</h2>
                        <p>A command-driven v6 file system implementation that can initialize and select a file-system image, copy files into and out of it, remove files, create directories, change directories, list directory contents, and exit the program.</p>
                    </section>
                    <section class="story-block">
                        <h2>How</h2>
                        <p>The project models a v6-style file system and exposes Unix-like operations through a terminal interface. It uses a file-system image with configurable block and inode counts, then maps commands such as <code>cpin</code>, <code>cpout</code>, <code>rm</code>, <code>mkdir</code>, <code>cd</code>, and <code>ls</code> to the underlying storage operations.</p>
                    </section>
                    <h2>Capabilities</h2>
                    <ul>
                        <li>Initialization v6 file system: initfs (filename) (# of block) (# of i-nodes)</li>
                        <li>Choose the v6 file system: v6Name (filename)</li>
                        <li>Copy external file into v6 file system: cpin (externalfile) (v6-file)</li>
                        <li>Copy file in v6 file system out to external file: cpout (v6-file) (externalfile)</li>
                        <li>Remove file: rm (v6-file)</li>
                        <li>Create new directory: mkdir (v6dir)</li>
                        <li>Change current directory: cd (v6dir)</li>
                        <li>Display files in current directory: ls</li>
                        <li>Exit the program: q</li>
                    </ul>
                </div>
            </section>
        </div>
    </main>
</template>

<script>
import { defineComponent, ref } from 'vue';
import ImageEnlarge from '@/components/ImageEnlarge.vue';

export default defineComponent({
    name: 'ProjectPage',
    components: {
        ImageEnlarge,
    },
    setup() {
        const currentCategory = ref('games');
        const categories = [
            { id: 'games', name: 'Games' },
            { id: 'ai', name: 'AI/ML' },
            { id: 'systems', name: 'Systems' }
        ];

        return {
            currentCategory,
            categories
        };
    }
});
</script>

<style scoped>
main { 
    text-align: left;
    background-color: var(--color-bg);
    padding: 20px;
}

.category-navigation {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-bottom: 30px;
    padding: 10px;
    background-color: var(--color-bg-elevated);
    border-radius: 8px;
    border: 1px solid var(--color-border);
}

.category-btn {
    padding: 8px 16px;
    border: none;
    border-radius: 4px;
    background-color: var(--color-surface);
    color: var(--color-text);
    cursor: pointer;
    font-size: 1.1em;
    transition: all 0.3s ease;
}

.category-btn.active {
    background-color: var(--color-accent);
    color: var(--color-bg);
}

.category-btn:hover {
    background-color: var(--color-accent);
    color: var(--color-bg);
}

.project-section {
    background-color: var(--color-bg-elevated);
    padding: 30px;
    border-radius: 8px;
    border: 1px solid var(--color-border);
    box-shadow: var(--shadow-card);
    margin-bottom: 30px;
}

.project-section h1 {
    color: var(--color-text);
    font-size: 1.8em;
    margin-bottom: 20px;
    text-align: center;
}

.project-section h2 {
    color: var(--color-text);
    font-size: 1.4em;
    margin: 20px 0 15px 0;
}

.project-details {
    padding: 20px;
}

.story-block {
    margin-bottom: 22px;
    padding: 18px 20px;
    background: var(--color-surface);
    border-left: 3px solid var(--color-accent);
    border-radius: 6px;
}

.story-block h2 {
    margin-top: 0;
}

.project-details ul {
    list-style-type: disc;
    padding-left: 20px;
    margin-bottom: 20px;
}

.project-details li {
    margin-bottom: 10px;
    color: var(--color-text-muted);
    line-height: 1.5;
}

.project-details p {
    color: var(--color-text-muted);
    line-height: 1.6;
    margin-bottom: 15px;
}

a {
    color: var(--color-accent);
    text-decoration: none;
    margin-left: 10px;
}

code {
    color: var(--color-accent);
}

a:hover {
    text-decoration: underline;
}

@media (max-width: 768px) {
    .category-navigation {
        flex-wrap: wrap;
    }

    .category-btn {
        font-size: 1em;
        padding: 6px 12px;
    }

    .project-section {
        padding: 20px;
    }

    .project-section h1 {
        font-size: 1.5em;
    }
}
</style>