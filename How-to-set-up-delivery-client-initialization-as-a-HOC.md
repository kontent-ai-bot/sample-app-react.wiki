# Introduction
In this article you can see another approach, how to load data from the Kentico Cloud using [High order component](https://reactjs.org/docs/higher-order-components.html) to achieve instantiation of the client to the high order component logic.

Disclaimer:
This approach is not meant to be the best practice definition. It is just a sample that javascript SDK is usable in various implementation approaches, that React offers.

# How to

As an example I will try to create an Article component to display the article by its code name.

First of all we need to set up logic for Kentico delivery client.
1. Install [Kentico Cloud Delivery JavaScript SDK](https://github.com/Enngage/KenticoCloudDeliveryTypeScriptSDK)
```
npm i kentico-cloud-delivery-typescript-sdk --save
```
2. Create an Article model (It is possible to use [model generator](https://www.npmjs.com/package/kentico-cloud-model-generator-utility))
```
import {  ContentItem } from 'kentico-cloud-delivery-typescript-sdk';

export class Article extends ContentItem {
   constructor(){
        super({
            propertyResolver: ((fieldName) => {

                if (fieldName === 'teaser_image'){
                    return 'teaserImage';
                }

                if (fieldName === 'post_date'){
                    return 'postDate';
                }

                if (fieldName === 'body_copy'){
                    return 'bodyCopy';
                }

                if (fieldName === 'related_articles'){
                    return 'relatedArticles';
                }

                if (fieldName === 'url_pattern'){
                    return 'urlPattern';
                }
            }),
        })
    }
}
```
3. Now set up the Delivery client configuration (more configuration options are described in [repository wiki](https://github.com/Enngage/KenticoCloudDeliveryTypeScriptSDK/wiki/JavaScript-SDK))
```
import { DeliveryClientConfig, TypeResolver } from "kentico-cloud-delivery-typescript-sdk";
import { Article } from './ArticleModel';

export default new DeliveryClientConfig("975bf280-fd91-488c-994c-2f04416e5ee3",[
    new TypeResolver('article', () => new Article())
]);
```
4. Last preparation step before react component implementation is to define the HOC. Last call the module ```wthDeliveryClient.js``` and define whenever this high order component is used, it will access to property called ```client``` configured by the configuration set up in previous step.
```
import React, { Component } from "react";
import { DeliveryClient } from "kentico-cloud-delivery-typescript-sdk";


export default function withDeliveryClient(config) {

  return ChildComponent => {
    class WrapperComponent extends Component {

      render() {
        const client = new DeliveryClient(config);
        return <ChildComponent {...this.props} client={client} />;
      }
    }
    return WrapperComponent;
  };
}
```
5. I would like to use the separation for [presentation and container components](https://redux.js.org/docs/basics/UsageWithReact.html#presentational-and-container-components). Lets prepare the presentational component for article first.
```
import React, { Component } from 'react';

class Article extends Component {
    render() {
        return (
            <article>
                <header>
                    <h1>{this.props.title}</h1>
                </header>
                <img alt={this.props.teaserImageAlt} src={this.props.teaserImageSrc} width="500"/>
                <p>
                    {this.props.summary}
                </p>
                <div dangerouslySetInnerHTML={{__html: this.props.bodyCopy}} />
            </article>
        );
    }
}

export default Article;
```
6. Lets define the container component providing the data from Kentico Cloud by encapsulating it by the HOC component, that we have defined in step 4.In live-cycle method ```componentDidMount`` I am loading setting the subscription from data loaded by client provided by HOC and since i get the data I am storing them to the state of the component. In ``componentWillUnmount``` method I am disposing to the subscription to the data. If you application is using any state management framework ([redux](https://redux.js.org/), [flux](https://facebook.github.io/flux/), or any other) you wold probably call some reducer action to let know the state manager that the new data arrived instead of storing them to the state of the component itself.
```
import Article from './Article'

import React, { Component } from 'react';
import config from './deliveryClientConfig';
import withDeliveryClient from './withDeliveryClient';

class ArticleContainer extends Component {
    constructor(props) {
        super(props)
        this.state = {
            article: undefined
        }
    }

    componentDidMount() {
        this.subscription = this.props.client.item(this.props.codeName)
            .get()
            .subscribe(response => {
                this.setState({
                    article: response.item
                });
            });
    }

    componentWillUnmount() {
        this.subscription.dispose();
    }

    render() {
        if (!this.state.article) {
            return <Article />;
        }

        const { title, summary, bodyCopy } = this.state.article;
        const teaserAlt = this.state.article.teaserImage.assets[0].description;
        const teaserUrl = this.state.article.teaserImage.assets[0].url;

        return (
            <Article title={title.value} summary={summary.value} bodyCopy={bodyCopy.value} teaserImageAlt={teaserAlt} teaserImageSrc={teaserUrl} />
        );
    }
}

export default withDeliveryClient(config)(ArticleContainer);
```
7. The last thing is to use newly created component in your application. (Mind that i am importing the container component that is rendering the output).
```
import React, { Component } from 'react';

import Article from './Components/ArticleContainer';

class App extends Component {
  render() {
    return (
      <div className="App">
        <Article codeName="on_roasts" />
      </div>
    );
  }
}

export default App;
```

# Example
Whole example is stored in the https://github.com/Kentico/cloud-sample-app-react/tree/master/examples/hoc.
I have generated the react app using [create-react-app](https://github.com/facebook/create-react-app) npm package an then I went through the steps above.
To run it just enter this folder and run:
```
npm install
npm start
```

Here you go, you gave your article loaded from Kentico Cloud.

![Article screen shot](https://raw.githubusercontent.com/Kentico/cloud-sample-app-react/master/docs/assets/HOC_article.png)