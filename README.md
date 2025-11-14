# One-Shortcode-Universal-System
One-Shortcode Universal System বানিয়ে দিচ্ছি — যেখানে তুমি একই শর্টকোড ব্যবহার করে:  
✔ গ্রিড (Grid) 
✔ লিস্ট (List) 
✔ ক্যারোসেল (Swiper/Slider)  

দেখাতে পারবে এবং:  
✔ ক্যাটাগরি সেট করতে পারবে 
✔ ছবির সাইজ সেট করতে পারবে 
✔ ডেস্কটপ/ট্যাব/মোবাইল কলাম নিয়ন্ত্রণ করতে পারবে

**🔧 Step 1 — functions.php এ কোড যুক্ত করো

(Slider কাজের জন্য WP-এ Swiper JS CDN অটো লোড হবে)**

// MASTER SHORTCODE: [post_view type="grid" category="news" image="150x150" desktop="3" tablet="2" mobile="1" limit="6"]

add_shortcode("post_view", function($atts){

    $atts = shortcode_atts([
        'type' => 'grid', // grid | list | carousel
        'category' => '',
        'limit' => 6,
        'image' => '150x150',
        'desktop' => 3,
        'tablet' => 2,
        'mobile' => 1
    ], $atts);

    if(empty($atts['category'])) return "<p style='color:red'>⚠ Please add category slug: category=\"your-slug\"</p>";

    list($w,$h) = array_map('intval', explode("x", $atts['image']));
    $uid = "pv_".wp_rand(1000,9999);

    // Query
    $q = new WP_Query([
        'post_type' => 'post',
        'posts_per_page' => intval($atts['limit']),
        'category_name' => sanitize_text_field($atts['category']),
        'orderby' => 'date',
        'order' => 'DESC'
    ]);

    if(!$q->have_posts()) return "<p>No posts found.</p>";

    ob_start();
    
    echo "<style>
    #$uid .item { display:flex; align-items:center; gap:10px; }
    #$uid img { width:{$w}px; height:{$h}px; object-fit:cover; border-radius:6px; }
    
    /* GRID */
    #$uid.grid{ display:grid; gap:15px; grid-template-columns:repeat({$atts['mobile']},1fr);}
    @media(min-width:768px){#$uid.grid{grid-template-columns:repeat({$atts['tablet']},1fr);}}
    @media(min-width:1024px){#$uid.grid{grid-template-columns:repeat({$atts['desktop']},1fr);}}

    /* LIST */
    #$uid.list .item{flex-direction:row;}

    /* SWIPER */
    .swiper-button-prev, .swiper-button-next{color:#555;}
    </style>";

    // HTML start
    if($atts['type']=="carousel"){
        echo "<div class='swiper' id='$uid'><div class='swiper-wrapper'>";
    } else {
        echo "<div id='$uid' class='{$atts['type']}'>";
    }

    while($q->have_posts()): $q->the_post();
        $img = get_the_post_thumbnail(get_the_ID(), [ $w, $h ], ['loading'=>'lazy']);
        if(!$img) $img = "<img src='https://via.placeholder.com/{$w}x{$h}?text=No+Image'>";

        if($atts['type']=="carousel"){
            echo "<div class='swiper-slide item'><a href='".get_permalink()."'>$img <span>".wp_trim_words(get_the_title(),10,"...")."</span></a></div>";
        } else {
            echo "<div class='item'><a href='".get_permalink()."'>$img <span>".wp_trim_words(get_the_title(),10,"...")."</span></a></div>";
        }

    endwhile;
    wp_reset_postdata();

    echo "</div>";

    if($atts['type']=="carousel") {
        echo "<div class='swiper-button-prev'></div><div class='swiper-button-next'></div>
        <script>
        document.addEventListener('DOMContentLoaded', function(){
            new Swiper('#$uid', {
                slidesPerView: {$atts['mobile']},
                spaceBetween: 15,
                breakpoints:{
                    768:{slidesPerView:{$atts['tablet']}},
                    1024:{slidesPerView:{$atts['desktop']}}
                },
                navigation:{
                    nextEl:'.swiper-button-next',
                    prevEl:'.swiper-button-prev'
                }
            });
        });
        </script>";
    }

    echo "</div>";

    // Load Swiper assets only once
    wp_enqueue_script("swiper","https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.js",[],null,true);
    wp_enqueue_style("swiper","https://cdn.jsdelivr.net/npm/swiper@11/swiper-bundle.min.css");

    return ob_get_clean();
});



🧪 কিভাবে ব্যবহার করবে
✔ Grid View
[post_view type="grid" category="technology" image="150x150" desktop="3" tablet="2" mobile="1" limit="6"]

✔ List View
[post_view type="list" category="news" image="120x120" limit="5"]

✔ Carousel (Slider)
[post_view type="carousel" category="education" image="160x160" desktop="4" tablet="2" mobile="1" limit="10"]


👍 সুবিধা
| ফিচার                         | সাপোর্ট |
| ----------------------------- | ------- |
| Grid / List / Carousel        | ✔       |
| Custom Image Size             | ✔       |
| Desktop/Tablet/Mobile Columns | ✔       |
| Responsive Breakpoints        | ✔       |
| Category Based                | ✔       |
| Unlimited Use                 | ✔       |

