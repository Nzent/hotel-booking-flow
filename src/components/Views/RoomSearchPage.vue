<script>

</script>

<template>
    <!-- top image -->
    <div class="top-image">
        <img src="/banner.jpg" alt="banner">
    </div>
    <!-- title -->
    <h3>
        Book a room
    </h3>
    <!-- selector -->
    <div class="selection-container">
        <select name="people-count" placeholder="Persons">
            <option value="1">
                <span>

                    <img src="/svgs/users.svg" alt="">
                </span>
                <span>
                    1
                </span>
            </option>
            <option value="2">2</option>
            <option value="3">3</option>
            <option value="4">4</option>
        </select>
        <input type="date" name="" id="">
    </div>
    <!-- button -->
    <button>Search for rooms</button>
</template>


<style scoped>
h3 {
    color: #0f172a;
    font-size: xx-large;
    margin-top: 5px;
    margin-bottom: 5px;
}

.selection-container {
    display: flex;
    gap: 5px;
    margin-bottom: 20px;
}

.top-image {
    overflow: hidden;
    background-image: center;
    background-color: white;
    border-radius: 1em;
    height: 400px;
    width: 1000px;
}

option {
    color: #0f172a;
}
</style>