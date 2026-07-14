FILE: src/main.tsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")!).render(
    <React.StrictMode>
        <App />
    </React.StrictMode>
);

FILE: src/App.tsx
import QueryRunner from "./pages/QueryRunner/QueryRunner";

function App() {
    return <QueryRunner />;
}

export default App;

FILE: src/index.css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html,
body,
#root {
    width: 100%;
    height: 100%;
}

body {
    font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    background-color: #f5f6f8;
    color: #333;
}
FILE: src/components/Layout/Layout.tsx
import { ReactNode } from "react";
import styles from "./Layout.module.css";

interface LayoutProps {
    children: ReactNode;
}

function Layout({ children }: LayoutProps) {
    return (
        <div className={styles.layout}>
            {children}
        </div>
    );
}

export default Layout;



FILE: src/components/Layout/Layout.module.css
.layout {
    width: 100%;
    min-height: 100vh;
    padding: 24px;
}
FILE: src/pages/QueryRunner/QueryRunner.tsx
import Layout from "../../components/Layout/Layout";
import styles from "./QueryRunner.module.css";

function QueryRunner() {
    return (
        <Layout>

            <div className={styles.container}>

                <div className={styles.section}>
                    Header
                </div>

                <div className={styles.section}>
                    Toolbar
                </div>

                <div className={styles.section}>
                    SQL Editor
                </div>

                <div className={styles.section}>
                    Status Bar
                </div>

                <div className={styles.section}>
                    Results Grid
                </div>

            </div>

        </Layout>
    );
}

export default QueryRunner;



FILE: src/pages/QueryRunner/QueryRunner.module.css
.container {
    display: flex;
    flex-direction: column;
    gap: 20px;
}

.section {
    background: #ffffff;
    border: 1px solid #d8d8d8;
    border-radius: 8px;
    padding: 20px;
    min-height: 70px;

    display: flex;
    align-items: center;
}
Run the application
npm run dev
