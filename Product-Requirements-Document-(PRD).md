# 📌 Product Requirements Document (PRD) 

## 🧩 Overview

The **File Renamer** is a Next.js web application that enables bulk file renaming using customizable patterns. It provides an intuitive interface for organizing files with placeholders like {counter}, {date}, and {text}, with all processing done client-side for privacy.

## 🎯 Goals

* Enable users to rename 100+ files simultaneously
* Support flexible naming patterns with smart placeholders
* Provide real-time previews before applying changes
* Maintain zero server dependency (100% browser-based)
* Offer one-click export of renamed files

## 👥 Target Audience

<table>
    <thead>
      <tr>
        <th>User Type</th>
        <th>Use Case</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Photographers</td>
        <td>Rename batches of images <code>(DSC_{date}_{counter}.jpg)</code></td>
      </tr>
      <tr>
        <td>Researchers</td>
        <td>Standardize dataset filenames <code>(StudyA_2024_Data_{counter}.csv)</code></td>
      </tr>
      <tr>
        <td>Office Workers</td>
        <td>Organize documents <code>(Contract_{text}_{date}.pdf)</code></td>
      </tr>
      <tr>
        <td>Developers</td>
        <td>Clean up project assets <code>(component_{counter}.tsx)</code></td>
      </tr>
    </tbody>
  </table>

## 🧰 Core Features
### 1. File Upload System

* Drag-and-drop interface
* Multi-file selection (images, PDFs, text files)
* File type filtering

### 2. Pattern Engine

<table>
    <thead>
      <tr>
        <th>Placeholder</th>
        <th>Example Output</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>{counter}</td>
        <td>001, 002, 003</td>
      </tr>
      <tr>
        <td>{date}</td>
        <td>2024-07-20</td>
      </tr>
      <tr>
        <td>{text}</td>
        <td>Original filename (without extension)</td>
      </tr>
    </tbody>
  </table>

### 3. Preview & Export
* Side-by-side comparison of original/new filenames\
* Download options:
1. Individual files
2. ZIP archive (for bulk exports)

## 🚫 Out of Scope (MVP)
* Cloud storage integration
* User accounts/history
* Mobile app version
* AI-powered naming suggestions

## ✅ Feature Status
<table>
    <thead>
      <tr>
        <th>Feature</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>File upload</td>
        <td>✅ Implemented</td>
      </tr>
      <tr>
        <td>Pattern builder</td>
        <td>✅ Implemented</td>
      </tr>
      <tr>
        <td>Real-time preview</td>
        <td>✅ Implemented</td>
      </tr>
      <tr>
        <td>PDF/DOCX Export</td>
        <td>🔄 In progress</td>
      </tr>
      <tr>
        <td>Preset patterns</td>
        <td>❌ Planned (v2.0)</td>
      </tr>
    </tbody>
  </table>

## 📊 Key Performance Indicators
### 1. User Adoption

* Number of files processed per session
* Most frequently used placeholders

### 2. Technical Performance

* Average processing time per 100 files
* Browser/device usage statistics

