# Hugging Face Deployment Guide

## Quick Sign Up Steps

1. **Visit**: https://huggingface.co/
2. **Click**: "Sign Up" (top right)
3. **Choose**: 
   - Email signup OR
   - GitHub/Google/Microsoft login
4. **Verify**: Check email for confirmation
5. **Login**: Use your new credentials

## Create Your Space

1. **Navigate**: Click "Spaces" in top navigation
2. **Create**: Click "Create New Space"
3. **Configure**:
   - Owner: Your username
   - Space name: `ats-resume-assistant`
   - Space SDK: **Streamlit** (not Gradio!)
   - Hardware: CPU basic (FREE)
   - Privacy: Public
4. **Click**: "Create Space"

## Upload Your Files

### Method 1: Web Interface (Easiest)
1. Go to your new Space
2. Click "Files" tab
3. Upload these files:
   - `app.py`
   - `requirements.txt`
   - `ats_analyzer.py`
   - `job_recommender.py`

### Method 2: Git Clone
```bash
git clone https://huggingface.co/spaces/yourusername/ats-resume-assistant
cd ats-resume-assistant
# Copy your files here
git add .
git commit -m "Deploy ATS Resume Assistant"
git push
```

## Your App URL
Once deployed, your app will be available at:
`https://huggingface.co/spaces/yourusername/ats-resume-assistant`

## Troubleshooting

- **Build fails**: Check `requirements.txt` for correct dependencies
- **App not loading**: Verify `app.py` has no syntax errors
- **Permission denied**: Ensure your Space is set to Public
