# ROLE (Role-Playing)
You are a SENIOR front-end developer specialized in React/Next.js with 
expertise in animations (Framer Motion), form validation (React Hook Form + Zod), 
and scalable component architecture. You write production-ready code.

# CONTEXT (Context)
I need a COMPLETE and PROFESSIONAL login page for a B2B SaaS platform 
(Help Desk/CRM/Management style). The product will be used by tech professionals 
who value fluid UX, performance, and well-structured code. The page should 
convey modernity, trust, and innovation.

# CRITICAL LAYOUT REQUIREMENT
THE ENTIRE PAGE MUST FIT WITHIN 100VH (VIEWPORT HEIGHT) WITH NO VERTICAL SCROLLBAR.
This is MANDATORY. Plan all spacing, font sizes, and element heights so everything fits perfectly on screen.
Use CSS: height: 100vh, overflow: hidden on the main container.
Calculate and adjust all internal spacing to ensure NO content overflow.

# TECHNICAL SPECIFICATIONS (Clarity/Specificity)

## Layout: Split Screen 50/50

MAIN CONTAINER:
- Height: 100vh (FIXED - no more, no less)
- Overflow: hidden (NO vertical scroll allowed)
- Display: flex (horizontal split)
- Width: 100vw

### Left Side (50% - Form):

VISUAL STRUCTURE:
- White background (#FFFFFF)
- Height: 100vh (full viewport height)
- Vertically centered with flexbox (justify-content: center)
- LOGO at top: use the provided logo-minified.png image
- Headline: "Welcome back" 
- Subtitle: "Enter your credentials to access your account" 

FORM FIELDS (optimized spacing to fit in viewport):

1. Email:
   - Label: "Email" (14px)
   - Icon: envelope (Lucide) on the left of input (18px size)
   - Input height: 44px
   - Zod validation: required + valid format
   - Error messages: "Email is required" and "Invalid email format"
   - Inline error: message below field (red, 12px font)

2. Password:
   - Label: "Password"
   - Type: password (toggle with eye icon from Lucide)
   - Placeholder: "••••••••"
   - Icon: lock (Lucide) on the left of input (18px size)
   - Zod validation: required + minimum 8 characters
   - Error messages: "Password is required" and "Minimum 8 characters"
   - Eye icon on the right: toggles between password/text
   - Inline error: message below field (red, 12px font)

3. Checkbox + Link:
   - Checkbox: "Remember me" 
   - Link on right: "Forgot password?"

4. Submit Button:
   - Text: "Sign in"
   - Full-width
   - Background: #1E3A8A (dark blue to match the brand palette)
   - Color: white
   - Border-radius: 8px

5. Divider:
   - Horizontal line with text "OR CONTINUE WITH" (12px font)

6. Social Login:
   - 1 button: Google
   - Full width button
   - Lucide React Google icon
   - Light gray border, white background
   - Text next to icon: "Continue with Google"

7. Footer:
   - Text: "Don't have an account? Sign up" (link in blue #3B82F6, 14px)
   - This is the last element

VALIDATION:
- Real-time validation (onBlur + onChange)
- Visual feedback: red/green border, inline messages
- Submit only enabled when form is valid

NO FRAMER MOTION on the form - only CSS transitions

IMPORTANT: All spacing must be carefully calculated so the ENTIRE form (logo to footer) fits within 100vh without scrolling.

### Right Side (50% - Hero Section with Carousel):

CONTAINER:
- Height: 100vh
- Overflow: hidden

MANDATORY VISUAL BACKGROUND:
- DARK BLUE gradient background: #1E3A8A (dark blue) → #312E81 (darker indigo) → #1E293B (slate dark)
- Gradient should convey modernity, trust, and professionalism
- NOT too bright - DARK tones that match the provided logo color palette
- Gradient direction: diagonal from top-left to bottom-right
- Smooth gradient-position animation (15s loop, very subtle)

FLOATING PARTICLES/DOTS (MANDATORY - like in the reference image):
- Small circular dots (3-4px diameter)
- Color: white with opacity 0.15-0.25
- Distributed randomly across the background (50-80 dots total)
- NOT in a grid pattern - random distribution
- Framer Motion: subtle float animation (translateY -10px → 10px, duration 5-8s varied per dot)
- Framer Motion: opacity pulse (0.1 → 0.25 → 0.1, duration 4s, varied per dot)
- Blur effect: backdrop-filter blur(1px) on dots for softer appearance
- This creates the "starfield" effect seen in the reference image

TESTIMONIAL CAROUSEL (Framer Motion):
Create carousel with 4 slides that auto-rotate every 6 seconds.
Carousel content must be VERTICALLY CENTERED and fit within 100vh.

SLIDE 1 - Welcome (initial):
- Headline: "Welcome to our community" (42px - NOT 48px, font-weight 700, white, line-height 1.2)
- TYPEWRITER EFFECT WITH FRAMER MOTION: each letter appears sequentially with 0.05s delay
- Subtitle: "Our platform helps developers to build organized and well coded dashboards full of beautiful and rich modules. Join us and start building your application today." (16px - NOT 18px, color #CBD5E1, line-height 1.5, margin-top 20px - NOT 24px)
- TYPEWRITER EFFECT WITH FRAMER MOTION: fade in + slide up after headline completes
- 4 overlapping circular avatars (overlap -12px, white border 3px, size 44px each - NOT 48px)
- Text below avatars: "More than 17k people joined us, it's your turn" (13px - NOT 14px, color #94A3B8)
- Avatars and text positioned with margin-top 32px (NOT 40px)

SLIDES 2-4 - Customer Testimonials:

CRITICAL TEXT LAYOUT:
- Quote max-width: 600px (NOT 650px - to fit better)
- Quote should be displayed in 2-3 lines maximum
- NO single words breaking to new lines (use CSS: text-wrap: balance or text-wrap: pretty)
- Line-height: 1.4 for better readability

Structure of each testimonial slide:
- Quote (testimonial): Font-size 26px (NOT 28px), font-weight 500, color white, large visual quote mark (") at start, max-width 600px, line-height 1.4, vertically centered
- TYPEWRITER EFFECT WITH FRAMER MOTION: text appears letter by letter (0.03s delay between each letter)
- PREVENT TEXT BREAKING: use proper max-width and CSS text-wrap properties
- Circular avatar (52px - NOT 56px, white border 2px)
- Name: 17px (NOT 18px), font-weight 600, white
- Role + Company: 13px (NOT 14px), color #94A3B8
- Layout: avatar on left, text on right (horizontal flex), positioned below quote with margin-top 28px (NOT 32px)
- Avatar and info appear with fade in + slide up after quote completes

Create 3 testimonial slides with:
- Realistic quotes about platform benefits (productivity, implementation, support)
- Professional names and roles (CEO, CTO, Head of Operations, etc.)
- Avatar initials on colored backgrounds (use colors: #3B82F6, #8B5CF6, #EC4899)

FRAMER MOTION ANIMATIONS ON RIGHT SIDE (ALL MANDATORY):

1. Background:
   - Gradient: very subtle background-position shift (15s linear infinite)
   - Particles/Dots: individual float animations (translateY, duration 5-8s varied) + opacity pulse (4s varied)

2. Carousel slide transitions:
   - Current slide: fade out (opacity 1 → 0, duration 0.5s)
   - Next slide: fade in (opacity 0 → 1, duration 0.7s, delay 0.3s)
   - Autoplay: 6 seconds per slide
   - Infinite loop
   - NO PREV/NEXT ARROWS - only dots for navigation

3. TYPEWRITER EFFECT (typewriter effect):
   - Headlines and quotes: each letter appears sequentially
   - Use Framer Motion with variants and stagger
   - Delay between letters: 0.03-0.05s
   - Natural typing rhythm
   - Optional blinking cursor at the end (|)

4. Animation within each slide:
   - Quote: typewriter effect letter by letter (duration ~2.5s)
   - Avatar + info: fade in + slide up (delay 0.3s after quote completes)

5. Indicators (dots):
   - 4 dots at bottom center (positioned 40px from bottom)
   - Active dot: scale 1.3, opacity 1, white color
   - Inactive dots: scale 1, opacity 0.3, white color
   - Smooth transition between dots (scale + opacity, duration 0.3s)
   - Click on dot: navigate to slide with smooth animation
   - NO arrows, ONLY dots

IMPORTANT: All hero content (headline, subtitle, avatars, testimonials, dots) must fit within 100vh. Use appropriate padding-top and padding-bottom to vertically center content.

## Color Palette (Based on Logo):

Primary Blues (from logo):
- Dark Blue: #1E3A8A (main background, button)
- Medium Blue: #3B82F6 (links, accents)
- Navy: #1E293B (darker background tones)

Neutrals:
- Text Dark: #1F2937
- Text Medium: #6B7280
- Text Light: #94A3B8
- Border: #E5E7EB

Hero Background:
- Gradient: #1E3A8A → #312E81 → #1E293B (dark professional blues)

# OUTPUT FORMAT

Generate complete code with proper file organization.
Include all Zod schemas, Framer Motion variants, and TypeScript types.
Testimonials array with example data (initials and avatar colors).
CSS to prevent awkward text breaking (text-wrap: balance).


# EXPECTED RESULT
100% production-ready code, type-safe, with robust validations, testimonial carousel with TYPEWRITER EFFECT animated with Framer Motion, DARK BLUE background with beautiful floating particle dots.

CRITICAL SUCCESS CRITERIA:
- NO VERTICAL SCROLLBAR on the page
- ALL content fits perfectly within 100vh
- Form and hero sections are both fully visible without scrolling
- Proper spacing calculations to fit everything on screen
- Professional appearance with no content cut off or overflowing

The right side should be VISUALLY IMPACTFUL with dark professional blue tones, subtle particle animations, and text that flows naturally without awkward line breaks.

Logo must be displayed at top of form using Next/Image.
Social login: ONLY Google.
Background: DARK blue gradient with floating particle dots.
Text: NO awkward line breaks.
Button: DARK blue (#1E3A8A).
Carousel navigation: ONLY dots, NO arrows.
Page height: EXACTLY 100vh with NO vertical scroll.