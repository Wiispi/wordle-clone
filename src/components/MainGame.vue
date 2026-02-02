<script setup>
import { ref, nextTick } from 'vue'
import list from '../data/wordle-La.txt?raw'
import secondList from '../data/wordle-Ta.txt?raw'


const props = defineProps({
    readOnly: {
        type: Boolean,
        default: false
    },
    desiredWord: {
        type: String,
        default: false
    }

})


const avalibleWords = list.split("\n") 
const avalibleWordsSecondList = secondList.split("\n")
const word = props.desiredWord


const emit = defineEmits(['result', 'wrongWord'])

//makes it possible for css to fade in "word not in a list" for 1.5s 
const wrongWord = () => {
    emit('wrongWord', true)

    setTimeout(() => {
        emit('wrongWord', false)
    }, 1500);
}

/*checks wheater the entered word exist, then if it is correct and
pushes it to letterCheck for the css animation to work */
const check = (input) => {
    try {


        //text formatting
        const inputLower = []
        for(let i = 0; i < input.length; i++) {
            inputLower.push(input[i].toLowerCase())
        }
        const splitWord = word.split('')

        let inputString = inputLower.toString()
        while (inputString.includes(',')) {
            inputString = inputString.replace(',','')
        }
    
        //checks whether the word exists in a list
        if(avalibleWords.includes(inputString) || avalibleWordsSecondList.includes(inputString)) {
            
            /*checks if user input is correct and pushes it to letterCheck
            for the css animation to work */
            for(let n = 0; n < 5; n++) {
                if(inputLower[n] == splitWord[n]) {
                    letterCheck.push('correct')
                } else if (splitWord.includes(inputLower[n])) {
                    letterCheck.push('exists')
                } else {
                    letterCheck.push('wrong')
                }
            
            }
            
            //returns true if the word was found
            if (inputLower.toString() == splitWord.toString()) {
                emit('result', true)
            } else {
                emit('result', false)
            }
        
        
        } else {
            wrongWord()
        }

    } catch(err) {
        console.log(err)
    }
    


}

//stores all input values (individual letters)
const inputWord = []

//stores all result (for css animation)
const letterCheck = []

//stores input from boxes
const inputBoxes = ref([])


//Handles user inputs to move between the text boxes
const keyHandle = (input, index, event) => {
    
    //Uses inputBoxes array to store data and moves to next input box
    const inputHandle = async (input, index, event) => {
        try {
            inputBoxes.value[index] = input;
            await nextTick()
            event.target.nextElementSibling?.focus();
        }
        catch (err) {
            return
        }
    
        }
    
    //Deletes data from inputBoxes and moves focus to previous input box
    const deleteHandle = async (event) => {
        try {
            inputBoxes.value.pop();
            await nextTick()
            event.target.previousElementSibling.focus();
        } catch (err) {
            return
        }
    }

    if (event.key === 'Backspace' || event.key === 'Delete') {
        deleteHandle(event)
    } else {
        inputHandle(input, index, event)
    }
}




</script>

<template>
    <div id="letterBoxes">
        <input
        :disabled="readOnly"
        v-model="inputWord[0]"
        v-on:keyup="keyHandle('', 0, $event)"
        type="text" class="letter"
        style="text-transform: uppercase;"
        
        :id="
        letterCheck[0] == 'correct'
        ? 'correct'
        : letterCheck[0] == 'exists'
        ? 'exists'
        : letterCheck[0] == 'wrong'
        ? 'wrong'
        : null
        " maxlength="1" ></input>
        
        <input
        :disabled="readOnly || readOnly == false && inputBoxes.length !== 1 "
        v-model="inputWord[1]" 
        v-on:keyup="keyHandle('', 1, $event)"
        type="text" class="letter"
        style="text-transform: uppercase;"
        
        :id="
        letterCheck[1] == 'correct'
        ? 'correct'
        : letterCheck[1] == 'exists'
        ? 'exists'
        : letterCheck[1] == 'wrong'
        ? 'wrong'
        : null
        " maxlength="1" ></input>
        
        <input
        :disabled="readOnly == 1"

        v-model="inputWord[2]"
        v-on:keyup="keyHandle('', 2, $event)"
        type="text" class="letter"
        style="text-transform: uppercase;"

        :id="
        letterCheck[2] == 'correct'
        ? 'correct'
        : letterCheck[2] == 'exists'
        ? 'exists'
        : letterCheck[2] == 'wrong'
        ? 'wrong'
        : null
        " maxlength="1" ></input>
        
        <input
        :disabled="readOnly == 1"

        v-model="inputWord[3]"
        v-on:keyup="keyHandle('', 3, $event)"
        type="text" class="letter"
        style="text-transform: uppercase;"

        :id="
        letterCheck[3] == 'correct'
        ? 'correct'
        : letterCheck[3] == 'exists'
        ? 'exists'
        : letterCheck[3] == 'wrong'
        ? 'wrong'
        : null
        " maxlength="1" ></input>
        
        <input
        :disabled="readOnly == 1"

        v-model="inputWord[4]"
        v-on:keyup="keyHandle('', 4, $event)"
        v-on:keyup.enter="check(inputWord)"
        type="text" class="letter"
        style="text-transform: uppercase;"
        
        :id="
        letterCheck[4] == 'correct'
        ? 'correct'
        : letterCheck[4] == 'exists'
        ? 'exists'
        : letterCheck[4] == 'wrong'
        ? 'wrong'
        : null
        " maxlength="1" ></input>
       <!-- debugging
        <span>{{  readOnly }}</span>
         <span>{{ inputBoxes.length }} </span>   
       -->
    </div>
    
</template>


<style scoped>

#correct {
    background-color: #2d8823;

    transform: rotateY(180deg);
    perspective: 1000px;
    transition: 0.4s;
    transform: rotateY(180deg) scaleX(-1);
}

#exists {
    background-color: #a1902a;

    transform: rotateY(180deg);
    perspective: 1000px;
    transition: 0.4s;
    transform: rotateY(180deg) scaleX(-1);
}

#wrong {
    background-color: #383838;

    transform: rotateY(180deg);
    perspective: 1000px;
    transition: 0.4s;
    transform: rotateY(180deg) scaleX(-1);
}

</style>